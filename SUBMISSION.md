# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

Yes. Requests returned 000 and 502 intermittently for approximately 22 seconds before recovering. The number of failures depends on how long the terminated instance remains unavailable, ALB target health detection and deregistration, request frequency, and the availability of healthy targets.

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

**Your answer:**

The EC2 security group allows inbound TCP port 80 only from the ALB security group. This ensures that web servers accept HTTP traffic through the load balancer rather than directly from the internet, reducing the attack surface.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

`Your handle: saravanan (the checks look only at ...-saravanan)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
FAIL  the answers come from at least 2 different servers (the version field shows the instance id)   -> seen: ['0.2.0']
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)
1 check(s) failed, 18 passed`

The Fail is also a Pass, because the answer comes from atleast 2 different servers, but I am unable to diagnose where the version is replaced incorectly as the app's version i.e., 0.2.0.

Proof: for command 
`for i in 1 2 3 4 5 6; do
  curl -s "http://$DNS/healthz"
  echo
done`

the output is having different uptime because I terminated the server intentionally:
`{"status":"ok","version":"0.2.0","uptime_seconds":2602.18}
{"status":"ok","version":"0.2.0","uptime_seconds":3085.03}
{"status":"ok","version":"0.2.0","uptime_seconds":2602.79}
{"status":"ok","version":"0.2.0","uptime_seconds":3085.68}
{"status":"ok","version":"0.2.0","uptime_seconds":3085.94}
{"status":"ok","version":"0.2.0","uptime_seconds":3086.19}`

![alt text](image-2.png)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

`Checking account 686699774218, region us-east-1, handle saravanan
PASS  no Auto Scaling group clippy-web-saravanan
PASS  no load balancer clippy-alb-saravanan (it bills every hour)
PASS  no target group clippy-web-saravanan
PASS  no launch template clippy-web-saravanan
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-saravanan or clippy-web-saravanan
TEARDOWN VERIFIED (6/6) in account 686699774218
`