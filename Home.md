> https://technologyconversations.com/2017/06/16/automating-jenkins-docker-setup/

> https://support.cloudbees.com/hc/en-us/articles/219257077-CSRF-Protection-Explained

> http://www.greenreedtech.com/creating-jenkins-credentials-via-the-rest-api/

> https://vsupalov.com/docker-env-vars/


#### 如何使用 username，password 调用 Gitlab Users API
> http://python-gitlab.readthedocs.io/en/stable/api-usage.html

#### 使用用户名 session 登陆获取 token
> http://python-gitlab.readthedocs.io/en/stable/api-usage.html
> https://gist.github.com/gpocentek/bd4c3fbf8a6ce226ebddc4aad6b46c0a

#### mongodb
> https://hub.docker.com/_/mongo/

#### mongo-express
> https://github.com/mongo-express/mongo-express-docker/tree/c65871c94790ca0446ec222c5961a2d01c701cc0
> https://github.com/mongo-express/mongo-express

gitlab-runner自动注册方案：
> https://github.com/ayufan/gitlab-ci-multi-runner/blob/master/docs/configuration/advanced-configuration.md
> https://docs.gitlab.com/ce/ci/docker/using_docker_build.html

gitlab-ci搭建方案
> https://blog.m31271n.com/2017/08/22/通过-GitLab-构建自己的-CI-CD-Pipeline/
> https://ithelp.ithome.com.tw/articles/10187654
> https://docs.gitlab.com/ee/ci/pipelines.html
> https://docs.gitlab.com/ee/ci/triggers/README.html#ci-job-token
> https://docs.gitlab.com/ce/ci/

centos7镜像权限BUG解决方案：
> https://forums.docker.com/t/any-simple-and-safe-way-to-start-services-on-centos7-systemd/5695/8

API注册Jenkins.Credentials方案
> http://www.greenreedtech.com/creating-jenkins-credentials-via-the-rest-api/

API获取Jenkins.crumb_token方案
> https://support.cloudbees.com/hc/en-us/articles/219257077-CSRF-Protection-Explained

针对gitlab-runner自动化注册的套路
> https://gitlab.com/gitlab-org/gitlab-ce/issues/24030

针对runner自动化问题，被贡献的方案，但是没有被merge
> https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/6642

gitlab-runner的config高级配置
> https://docs.gitlab.com/runner/configuration/advanced-configuration.html


network只针对于cache的容器，针对于这一特性，使gitlab-runner容器的network_mode使用host网络，让www.gci.cn域名在host机上查找，解决域名未备案，找不到域名的问题，另：不依赖域名备案，让服务器更模块化
> https://gitlab.com/gitlab-org/gitlab-runner/issues/2699