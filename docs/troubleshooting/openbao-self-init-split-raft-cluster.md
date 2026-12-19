# OpenBao self-initialization split the Raft cluster: three healthy one-node clusters

| | |
|---|---|
| **Area** | Security / Secrets |
| **Severity** | Silent split brain: every node healthy, each with different secrets |
| **Environment** | OpenBao 2.7.4, integrated Raft storage, static-key seal, `initialize` stanza for self-initialization |
| **Fixed in** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `base/openbao/init-args.sh` ([ADR-0010](../architecture/decisions/0010-openbao-as-the-secret-manager.md)) |

## Symptom

Three OpenBao nodes, the same config on each, `retry_join` pointing at all three. Every node reported itself initialized and unsealed, and every readiness probe passed. But the Raft peer list on the first node showed only itself:

```bash
bao operator raft list-peers
# Node         Address           State     Voter
# openbao-0    openbao-0:8201    leader    true
```

The second and third nodes' logs had this, a few seconds after they started:

```
core: security barrier not initialized
storage.raft: heartbeat timeout reached, starting election
storage.raft: election won: term=2 tally=1
core: acquired HA initialization lock
core: security barrier initialized: shares=1 threshold=1
core: failed to retry join raft cluster: ... raft is already initialized
```

## Impact

Three separate clusters, each with its own generated secrets. Behind a Service that load-balances across all pods, a client would read one value now and a different one on the next request. ExternalSecrets would flap, Keycloak's client secrets would stop matching ArgoCD's, and nothing would report unhealthy. On a real cluster: data written to one node invisible to the others, and losing a pod means losing whatever only it held.

## Background

- **Self-initialization** (the `initialize` stanza): on first start with empty storage, OpenBao initializes itself and runs a list of API requests from the config file, then revokes the root token it used. It needs an auto-unseal seal, here the static key.
- **Raft joining** (`retry_join`): a new node with empty storage asks the listed peers to let it join their cluster.
- Both apply to a node with empty storage. One says "start a new cluster", the other "join an existing one".

## Investigation

1. **Was the network the problem?** No. With the same three containers and the same config minus the `initialize` stanza, the second and third nodes joined within a second and `list-peers` showed three voters.
2. **What did the logs show with the stanza?** A node with `initialize` configured didn't attempt to join right away. It waited for Raft's election timeout, became leader of a cluster of one, initialized it, and only then tried to join, which failed because it was already initialized.
3. **So the order is the cause.** With self-initialization configured, an empty node that hasn't joined within the election timeout starts its own cluster. It doesn't check whether a cluster already exists elsewhere.

## Root cause

- **Trigger:** the `initialize` stanza in the config of every node. In a StatefulSet every pod gets the same config.
- **Underlying cause:** self-initialization is a per-node decision made on empty storage. Nothing in it asks "is there already a cluster I should join?" Only one node of a new cluster may ever initialize.

## Fix

Give the `initialize` stanza to one node only, and only when it is really the first. The server command adds `-config=/openbao/selfinit/init.hcl` through a small script:

```sh
case "$HOSTNAME" in
  *-0) ;;          # only the first pod of the StatefulSet
  *) exit 0 ;;
esac
base=${HOSTNAME%-0}
for peer in "$base-1" "$base-2"; do
  if bao status -format=json -address="http://$peer.$base-internal:8200" 2>/dev/null |
      grep -q '"initialized": true'; then
    exit 0         # a cluster already exists: join it
  fi
done
echo "-config=/openbao/selfinit/init.hcl"
```

Tested with three containers: a fresh start gives one cluster of three voters, and wiping `openbao-0`'s storage and restarting it makes it rejoin the existing cluster instead of starting over.

## Why this works

`openbao-1` and `openbao-2` never have the stanza, so they can only ever join. `openbao-0` has it only when no other node answers as part of an initialized cluster, which on a new install is true (the StatefulSet starts pods in order, and the others don't exist yet), and after a volume loss is false (the others are still running). On a node whose own storage is already initialized the stanza does nothing anyway, so a normal restart is unaffected.

## Prevention

- **CI counts the voters.** The e2e job fails unless `bao operator raft list-peers` shows three voters. A split would show one, and every other check (health, unsealed, readiness) passes in a split.
- **Alerting:** `OpenBaoRaftUnhealthy` fires on autopilot reporting a failed peer, but not on a split, because each cluster of one is healthy by its own measure. The voter count is the check that catches it.

## Lessons learned

- "Healthy" is per node. A cluster's health needs a check on the cluster: how many voters, who the leader is, from every node's point of view.
- One-time bootstrap actions in a StatefulSet need exactly one owner, decided explicitly. The same template on every replica means every replica will try.
- Don't trust a join to win a race. Here it never even raced: the second node started well after the first was up and still initialized its own cluster, because with the stanza it waits out the election timeout before it tries to join.
