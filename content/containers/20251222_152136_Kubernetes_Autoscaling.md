---
title: "Autoscaling in Kubernetes: What I Learned the Hard Way"
EntryId: 20251222_152136_Kubernetes_Autoscaling
BatchId: poc_20261012_01
Section: "containers"
Topic: ai_general
Tags: ["devops", "leadership", "cloud", "architecture", "ai", "product"]
Headline: "Autoscaling in Kubernetes: What I Learned the Hard Way"
PresenterName: "Tharunkumar Gutha"
PresenterUrl: "https://www.linkedin.com/in/tharunkumar-gutha-117ab8240"
DatePublished: 10/17/2026 3:39:56 PM
Timestamp: 10/17/2026 3:39:56 PM
LinkedInUrl: "https://www.linkedin.com/posts/tharukumar-gutha-117ab8240_kubernetes-autoscaling-hpa-activity-7407251930432909312-mAvM?utm_source=share&utm_medium=member_android&rcm=ACoAAAHyN-gBAKJMkefc4iLPau4P0jmXe9XDXi8"
articleUrl: "https://www.linkedin.com/posts/tharukumar-gutha-117ab8240_kubernetes-autoscaling-hpa-activity-7407251930432909312-mAvM?utm_source=share&utm_medium=member_android&rcm=ACoAAAHyN-gBAKJMkefc4iLPau4P0jmXe9XDXi8"
Images:
  - "https://static.licdn.com/aero-v1/sc/h/5q92mjc5c51bjlwaj3rs9aa82"
  - "https://static.licdn.com/aero-v1/sc/h/2uoxvguhsfspfnmr6tvfuyw4y"
  - "https://static.licdn.com/aero-v1/sc/h/5xkjpykqkamtr6skk0vodqwd2"
  - "https://static.licdn.com/aero-v1/sc/h/2pdd1nk5ocycpv963y85l3bt4"
  - "https://media.licdn.com/dms/image/v2/C4D03AQEFCcOHgOgkVg/profile-displayphoto-shrink_100_100/profile-displayphoto-shrink_100_100/0/1516492517723?e=2147483647&amp;v=beta&amp;t=3bLIvFMCMu0UUcua1gk46WVASkFnu3D5n953KBKat9s"
  - "https://static.licdn.com/aero-v1/sc/h/c26vw8uiog92lvrqov98hvbxr"
  - "https://static.licdn.com/aero-v1/sc/h/6uk1ucphcxnwu1tvokzreyk9r"
  - "https://static.licdn.com/aero-v1/sc/h/73nr9uepxmoglbtk1070omywz"
  - "https://static.licdn.com/aero-v1/sc/h/cyolgscd0imw2ldqppkrb84vo"
  - "https://static.licdn.com/aero-v1/sc/h/aup4g97pdky3ff73gv9lyhjvx"
  - "https://static.licdn.com/aero-v1/sc/h/4chtt12k98xwnba1nimld2oyg"
  - "https://static.licdn.com/aero-v1/sc/h/5k9cgtx8rhoyqkcxfoncu1svl"
  - "https://static.licdn.com/aero-v1/sc/h/9w7euj0n5gnk6np2akf853sm3"
  - "https://static.licdn.com/aero-v1/sc/h/euqjj7tf5wvr33frd3x1jj9s"
  - "https://static.licdn.com/aero-v1/sc/h/adzjokfylbe8pvjr9h8iv96mw"
  - "https://static.licdn.com/aero-v1/sc/h/bk9xca6x9l1fga1tbzame3i3l"
  - "https://static.licdn.com/aero-v1/sc/h/8c0098stai8lcqypn95r47dew"
  - "https://static.licdn.com/aero-v1/sc/h/a9phzx7id2abubo45lgookfd"
  - "https://static.licdn.com/aero-v1/sc/h/4xg53nt8deu1y7tb1t3km8tfh"
  - "https://static.licdn.com/aero-v1/sc/h/5mebydpuuijm3uhv1q375inqh"
  - "https://static.licdn.com/aero-v1/sc/h/9zhm3eh2dq7vh2muo8xnfikxh"
  - "https://static.licdn.com/aero-v1/sc/h/l7s88viq07vqke49pnrbl5e4"
  - "https://static.licdn.com/aero-v1/sc/h/70k0g8kmgdfjjymflqqzipzxj"
  - "https://static.licdn.com/aero-v1/sc/h/ddi43qwelxeqjxdd45pe3fvs1"
  - "https://static.licdn.com/aero-v1/sc/h/29rdkxlvag0d3cpj96fiilbju"
  - "https://static.licdn.com/aero-v1/sc/h/4zqr0f9jf98vi2nkijyc3bex2"
  - "https://static.licdn.com/aero-v1/sc/h/8fkga714vy9b2wk5auqo5reeb"
  - "https://static.licdn.com/aero-v1/sc/h/5ofmdgombsj3cqmfn03qb7h60"
  - "https://static.licdn.com/aero-v1/sc/h/7kb6sn3tm4cx918cx9a5jlb0"
  - "https://static.licdn.com/aero-v1/sc/h/8wykgzgbqy0t3fnkgborvz54u"
  - "https://static.licdn.com/aero-v1/sc/h/92eb1xekc34eklevj0io6x4ki"
  - "https://static.licdn.com/aero-v1/sc/h/4ol9mo4lxvobj5ww3va90wz1o"
  - "https://static.licdn.com/aero-v1/sc/h/29h8hsjuomfp50lam5ipnc3uh"
  - "https://static.licdn.com/aero-v1/sc/h/9c8pery4andzj6ohjkjp54ma2"
  - "https://static.licdn.com/aero-v1/sc/h/1qowy8kvnj5rb38q87xcf1oll"
  - "https://static.licdn.com/aero-v1/sc/h/671xosfpvk4c0kqtyl87hashi"
  - "https://static.licdn.com/aero-v1/sc/h/iq0x9q37wj214o129ai1yjut"
  - "https://media.licdn.com/dms/image/v2/D5622AQGgzj6i1S32ug/feedshare-shrink_800/B56ZsvYX9lIYAg-/0/1766026479005?e=2147483647&amp;v=beta&amp;t=fQCP0Io0nxtG8jubyF82VjD4E1xmYnULsXNgsOOgfTs"
  - "https://static.licdn.com/aero-v1/sc/h/bn39hirwzjqj18ej1fkz55671"
  - "https://static.licdn.com/aero-v1/sc/h/a0e8rff6djeoq8iympcysuqfu"
  - "https://static.licdn.com/aero-v1/sc/h/asiqslyf4ooq7ggllg4fyo4o2"
  - "https://static.licdn.com/aero-v1/sc/h/admayac2rnonsqhz9v3rzwcyu"
  - "https://static.licdn.com/aero-v1/sc/h/985sqoiudwdfnuemt74raqc27"
CreatedAt: 2026-10-18T20:49:45.6832258Z
aliases:
  - "/articles/ai/20251222_152136_kubernetes_autoscaling/"
---

## Content

Autoscaling in Kubernetes: What I Learned the Hard Way

A few months ago, we had a production issue that looked simple on the surface.

Traffic was increasing.
Pods were running.
But users were still complaining about slow responses.

At first glance, everything looked healthy.

What was actually happening

Our application was CPU-bound during peak hours.
Pods were hitting limits, throttling started, and response time went up.

We already had Kubernetes.
But we were not using autoscaling correctly.

That incident forced me to understand autoscaling as a system, not a single feature.

Level 1: HPA (Horizontal Pod Autoscaler)

HPA was the first fix.

We configured it to scale pods based on CPU usage.

Result:
Traffic spike → more pods → traffic distributed → latency reduced.

This works best when:
	•	Your app is stateless
	•	Traffic pattern is predictable
	•	You want fast reaction to load

HPA saved us during peak traffic hours.

Level 2: VPA (Vertical Pod Autoscaler)

Later, we noticed another problem.

Some background jobs:
	•	Didn’t run often
	•	Consumed unpredictable memory
	•	Either over-requested resources or got OOM killed

This is where VPA helped.

VPA adjusted resource requests automatically based on real usage.

But one important lesson:
I never enable HPA and VPA together on the same workload unless there is a very clear reason.
They solve different problems and can fight each other if misused.

Level 3: Cluster Autoscaler

Scaling pods alone is not enough.

When HPA added more pods, nodes started running out of capacity.

Cluster Autoscaler fixed this:
	•	More pods → more nodes
	•	Less load → nodes scaled down
	•	Cloud cost stayed under control

This is the part many teams forget.

Key takeaway from real work

Autoscaling is not:
“Enable HPA and forget.”

Autoscaling is:
	•	HPA for traffic
	•	VPA for right-sizing
	•	Cluster Autoscaler for infrastructure cost

When all three work together, Kubernetes truly becomes self-healing and efficient.

Final takeaway

Autoscaling is not one tool — it is a system.
And once you design it correctly, production becomes much quieter.

#kubernetes #autoscaling #hpa #vpa #clusterautoscaler #devops #sre #cloudnative #platformengineering #scalability

## Summary (structured)

- Headline: Autoscaling in Kubernetes: What I Learned the Hard Way
- Section: ai
- Topic: ai_general
- Tags: devops, leadership, cloud, architecture, ai, product
- Presenter: Tharunkumar Gutha

## Summary (narrative)

This article focuses on the **ai_general** topic within the **ai** section.
It is associated with the following themes: devops, leadership, cloud, architecture, ai, product.
The headline, *Autoscaling in Kubernetes: What I Learned the Hard Way*, reflects the core idea of the piece.
The article is authored or presented by Tharunkumar Gutha.
Readers can follow the external link to view the full original content on LinkedIn.


## Media

![Article image](https://static.licdn.com/aero-v1/sc/h/5q92mjc5c51bjlwaj3rs9aa82)
![Article image](https://static.licdn.com/aero-v1/sc/h/2uoxvguhsfspfnmr6tvfuyw4y)
![Article image](https://static.licdn.com/aero-v1/sc/h/5xkjpykqkamtr6skk0vodqwd2)
![Article image](https://static.licdn.com/aero-v1/sc/h/2pdd1nk5ocycpv963y85l3bt4)
![Article image](https://media.licdn.com/dms/image/v2/C4D03AQEFCcOHgOgkVg/profile-displayphoto-shrink_100_100/profile-displayphoto-shrink_100_100/0/1516492517723?e=2147483647&amp;v=beta&amp;t=3bLIvFMCMu0UUcua1gk46WVASkFnu3D5n953KBKat9s)
![Article image](https://static.licdn.com/aero-v1/sc/h/c26vw8uiog92lvrqov98hvbxr)
![Article image](https://static.licdn.com/aero-v1/sc/h/6uk1ucphcxnwu1tvokzreyk9r)
![Article image](https://static.licdn.com/aero-v1/sc/h/73nr9uepxmoglbtk1070omywz)
![Article image](https://static.licdn.com/aero-v1/sc/h/cyolgscd0imw2ldqppkrb84vo)
![Article image](https://static.licdn.com/aero-v1/sc/h/aup4g97pdky3ff73gv9lyhjvx)
![Article image](https://static.licdn.com/aero-v1/sc/h/4chtt12k98xwnba1nimld2oyg)
![Article image](https://static.licdn.com/aero-v1/sc/h/5k9cgtx8rhoyqkcxfoncu1svl)
![Article image](https://static.licdn.com/aero-v1/sc/h/9w7euj0n5gnk6np2akf853sm3)
![Article image](https://static.licdn.com/aero-v1/sc/h/euqjj7tf5wvr33frd3x1jj9s)
![Article image](https://static.licdn.com/aero-v1/sc/h/adzjokfylbe8pvjr9h8iv96mw)
![Article image](https://static.licdn.com/aero-v1/sc/h/bk9xca6x9l1fga1tbzame3i3l)
![Article image](https://static.licdn.com/aero-v1/sc/h/8c0098stai8lcqypn95r47dew)
![Article image](https://static.licdn.com/aero-v1/sc/h/a9phzx7id2abubo45lgookfd)
![Article image](https://static.licdn.com/aero-v1/sc/h/4xg53nt8deu1y7tb1t3km8tfh)
![Article image](https://static.licdn.com/aero-v1/sc/h/5mebydpuuijm3uhv1q375inqh)
![Article image](https://static.licdn.com/aero-v1/sc/h/9zhm3eh2dq7vh2muo8xnfikxh)
![Article image](https://static.licdn.com/aero-v1/sc/h/l7s88viq07vqke49pnrbl5e4)
![Article image](https://static.licdn.com/aero-v1/sc/h/70k0g8kmgdfjjymflqqzipzxj)
![Article image](https://static.licdn.com/aero-v1/sc/h/ddi43qwelxeqjxdd45pe3fvs1)
![Article image](https://static.licdn.com/aero-v1/sc/h/29rdkxlvag0d3cpj96fiilbju)
![Article image](https://static.licdn.com/aero-v1/sc/h/4zqr0f9jf98vi2nkijyc3bex2)
![Article image](https://static.licdn.com/aero-v1/sc/h/8fkga714vy9b2wk5auqo5reeb)
![Article image](https://static.licdn.com/aero-v1/sc/h/5ofmdgombsj3cqmfn03qb7h60)
![Article image](https://static.licdn.com/aero-v1/sc/h/7kb6sn3tm4cx918cx9a5jlb0)
![Article image](https://static.licdn.com/aero-v1/sc/h/8wykgzgbqy0t3fnkgborvz54u)
![Article image](https://static.licdn.com/aero-v1/sc/h/92eb1xekc34eklevj0io6x4ki)
![Article image](https://static.licdn.com/aero-v1/sc/h/4ol9mo4lxvobj5ww3va90wz1o)
![Article image](https://static.licdn.com/aero-v1/sc/h/29h8hsjuomfp50lam5ipnc3uh)
![Article image](https://static.licdn.com/aero-v1/sc/h/9c8pery4andzj6ohjkjp54ma2)
![Article image](https://static.licdn.com/aero-v1/sc/h/1qowy8kvnj5rb38q87xcf1oll)
![Article image](https://static.licdn.com/aero-v1/sc/h/671xosfpvk4c0kqtyl87hashi)
![Article image](https://static.licdn.com/aero-v1/sc/h/iq0x9q37wj214o129ai1yjut)
![Article image](https://media.licdn.com/dms/image/v2/D5622AQGgzj6i1S32ug/feedshare-shrink_800/B56ZsvYX9lIYAg-/0/1766026479005?e=2147483647&amp;v=beta&amp;t=fQCP0Io0nxtG8jubyF82VjD4E1xmYnULsXNgsOOgfTs)
![Article image](https://static.licdn.com/aero-v1/sc/h/bn39hirwzjqj18ej1fkz55671)
![Article image](https://static.licdn.com/aero-v1/sc/h/a0e8rff6djeoq8iympcysuqfu)
![Article image](https://static.licdn.com/aero-v1/sc/h/asiqslyf4ooq7ggllg4fyo4o2)
![Article image](https://static.licdn.com/aero-v1/sc/h/admayac2rnonsqhz9v3rzwcyu)
![Article image](https://static.licdn.com/aero-v1/sc/h/985sqoiudwdfnuemt74raqc27)

