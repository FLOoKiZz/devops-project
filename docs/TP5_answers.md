# Lab sheet 5: answers
Team: saci rouighi djeradi receoui

## Exercise 1
(a) The connection goes from the cluster to GitHub. Argo CD runs inside the cluster and pulls the repository. GitHub never connects to our laptop.
(b) A GitHub Actions job would need a kubeconfig (cluster credentials) saved in GitHub, and the cluster API would have to be reachable from the internet. Argo CD only needs to read a public repository, so it needs no secret.
(c) The pull method (Argo CD) is the smaller target: no cluster credentials outside the cluster and no open inbound port.

## Exercise 2
(a) 1 replica after 20 seconds.
(b) selfHeal: true in syncPolicy.
(c) The manual fix is undone by Argo CD within seconds, so it does not stay in production.
(d) The engineer must make the change in Git (commit and push to the deploy branch) and let Argo CD apply it.

## Exercise 3
(a) 30 x 24 x 60 = 43200 minutes. 0.5 % of that is 216 minutes of total failure.
(b) We measured err=43 out of 200, so 0.215. It is close to the 0.2 that we injected. The small difference is chance.
(c) 216 / 0.215 = about 1005 minutes, so about 16.7 hours.
(d)
sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m]))
/
sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))
> 0.005

## Exercise 4
(a) git revert leaves a commit with the author, the date and a message, and the bad commit stays in the history. kubectl rollout undo only adds a revision with CHANGE-CAUSE <none>, and nothing in Git.
(b) main does not have our deploy: commits, so the apply puts the old files in the cluster. But selfHeal follows the deploy branch, so Argo CD undoes it and the cluster goes back to what deploy says.

## Exercise 5
(a) 16 decay and 4 static.
(b) The Service selects only app: scoreboard, and all 4 pods have this label. So traffic is shared between the 4 pods, and the ratio comes from the number of pods: 1 canary out of 4 is about 25 %.
(c) About 9 stable pods and 1 canary (1 out of 10).
(d) If we use kubectl delete, selfHeal sees a difference with Git and Argo CD creates the canary again. With git rm, we change the desired state, prune removes the canary, and the commit keeps a record.
(e) The metric is the error ratio (5xx share of scoreboard_http_requests_total). The rule: if the canary error ratio is higher than the stable one by more than a threshold (for example 1 %) over a few minutes, roll back automatically. Otherwise, promote it.
