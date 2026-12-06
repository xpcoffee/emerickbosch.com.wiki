This document is an information dump around maintaining/operating the author's version of the site.

## Quicklinks

Note: these are only valid for the emerickbosch.com stack. If you are not one if its maintainers, you will not be able to view these resources.

* [CodePipeline](https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines/emerickbosch/view?region=us-east-2)
* [Cloudwatch logs](https://us-east-2.console.aws.amazon.com/cloudwatch/home?region=us-east-2#logsV2:log-groups/log-group/emerickbosch)
* [CodeBuild project](https://us-east-2.console.aws.amazon.com/codesuite/codebuild/394808390738/projects/emerickbosch/history?region=us-east-2)
* [S3 bucket](https://s3.console.aws.amazon.com/s3/buckets/emerickbosch.com?region=us-east-2)
* [CloudFront distribution](https://console.aws.amazon.com/cloudfront/v3/home?#/distributions/E39D7N4LGIHOR2)
* [Certificate](https://console.aws.amazon.com/acm/home?region=us-east-1#/)
* [Hosted zone](https://console.aws.amazon.com/route53/v2/hostedzones#ListRecordSets/Z06103843BD1D5GETE7HY)
* [Domain](https://console.aws.amazon.com/route53/home#DomainDetail:emerickbosch.com)
* [Firewall (WAF web ACL)](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/emerickbosch-com-free-plan/f173dd8e-e4ef-4ed9-8407-2a61f2d60864/overview?region=global)
* [Umami analytics dashboard](https://cloud.umami.is) - website id `dfd66547-b1f8-447e-8108-66b70f4126a0`

## Third-party services

### Umami Cloud (visitor analytics)

* Free Hobby plan: 100k events/month, 1 site, 6 months of history. Cookieless.
* The script is added by `src/app/components/Analytics.tsx` (rendered from `src/app/layout.tsx`). It only counts visits on `emerickbosch.com`.
* Outbound link clicks show up as the `outbound-link-click` event, with the URL as event data.
* If Umami goes away or the plan limits change, remove `<Analytics />` from the root layout; nothing else depends on it.

## CloudFront pricing plan and firewall

* Distribution `E39D7N4LGIHOR2` is on the CloudFront flat-rate **Free** plan (since 2026-12-05): $0/month, no overage charges, 1M requests and 100 GB a month.
* The plan requires the WAF web ACL `emerickbosch-com-free-plan` to stay attached. Its rule `rate-limit-300-per-5min-per-ip` blocks any IP sending more than 300 requests in 5 minutes. Blocked requests don't count toward the allowance.
* CloudFront access logging to S3 is **off**, because the Free plan doesn't allow it. Older logs (2021 to 2026-12-05) are still in the `emerickbosch.com-cloudfront-logs` bucket. The Pro plan ($15/month) brings access logs back via CloudWatch Logs.
* Traffic overview: CloudFront console > Reports and analytics, and the firewall's dashboard.
* Managing the plan from the CLI (`aws pricing-plan-manager ...`) needs a recent AWS CLI.

## Infrastructure

![](https://github.com/xpcoffee/emerickbosch.com/blob/master/docs/deploymentdiagram.png)

## FAQ

### Why can't I see my changes aren't appearing in production?

This could be one of many issues.

* **The build is broken** - see the build logs in CloudWatch
* **Your browser is caching a previous version of the site** - open an incognito tab, if that shows your changes then this is likely the issue. Clear your browser cache and hard-reload the page.

### Why can't I see my changes in development?

* **Is your server running?**
* **Have you added/renamed/deleted files?** If so, kill and restart the dev server

### Why is the certificate in us-east-1 when the rest of the site in in us-east-2?

This is necessary in order to distribute the certificate to all edge-locations using CloudFront. See also https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html#https-requirements-aws-region


### Failure running dev server on windows `cannot find module /artifacts/index.win32-x64-msvc.node`

Need Microsoft VC++ tools https://aka.ms/vs/17/release/vc_redist.x64.exe

> from https://github.com/parcel-bundler/parcel/issues/7104#issuecomment-967260755
