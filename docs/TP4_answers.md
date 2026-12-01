# Lab sheet 4: answers
Team: saci rouighi djeradi receoui

## Exercise 1
- kube-apiserver: without it, nobody can talk to the cluster. kubectl and all the other components use it.
- etcd: without it, the cluster has no memory. It stores all objects (Deployments, Secrets...).
- kube-scheduler: without it, new pods stay Pending, because nobody chooses a node for them.

## Exercise 2
(a) A Service has a selector. It sends traffic to the pods whose labels match this selector, and the EndpointSlice keeps the list of their IPs.
(b) After the change, no pod has the label app: scoreboard-v2, so the selector matches nothing and ENDPOINTS shows <unset>.

## Exercise 3
(a) New pod: READY 0/1, RESTARTS 0. The old pod stays 1/1 Running and keeps serving traffic.
(b) RESTARTS after two minutes: 3.
(c) Readiness reads /readyz, which checks the database. It fails (503), so the pod is removed from the Service but not restarted. Liveness reads /healthz, which checks only the process, so it passes and there is no restart. In the second configuration liveness also reads /readyz, so it fails and Kubernetes restarts the container again and again.
(d) If the database is down, every replica fails liveness and all of them restart. No pod is left to serve, and the restarts (CrashLoopBackOff) make the incident worse. A dependency must be checked in readiness, not in liveness.

## Exercise 4
(a) The new pod was in ImagePullBackOff (0/1), because the image tag does not exist. The rolling update does not remove the old pod until the new one is ready, so the old pod kept running and the smoke test passed.
(b) rollout undo adds a new revision to the rollout history (revision 8). It does not rewind the history, and CHANGE-CAUSE is <none>, so it does not say who changed what.
(c) k8s/deployment.yaml still has the good image (...:27b6783e...), the same as the cluster. set image and undo never changed the file.

## Exercise 5
(a) The colleague can see none of the four changes (set env, patch, set image, scale). They are only in the cluster, not in Git.
(b) Argo CD (GitOps). It watches a Git branch and makes the cluster equal to it, and it undoes manual changes (selfHeal).
