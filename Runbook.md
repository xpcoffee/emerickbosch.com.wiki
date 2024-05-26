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
