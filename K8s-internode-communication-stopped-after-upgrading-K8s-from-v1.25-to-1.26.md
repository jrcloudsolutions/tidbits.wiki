Problem: Runner would not register with the GitLab application and giving an POST access error.

Solution: I exec into the runner pod while it up/running/looping and I could not curl the GitLab platform URL. So the runner could not successfully register.

The underlying issue was with the K8s service object called "gitlab-webservice-default" that is served by the nginx ingress controller was set to "externalTrafficPolicy: Local". This prevents any traffic from external nodes from connecting. The value was changed to "externalTrafficPolicy: Cluster"