# HOW-TO: Cold-Deploy Server set-up

## Part 1: Framework infrastructure overview: deploy focus keys

Each point represents a key-focus area developed by this build pipeline setup:

0. Applications will be deployed as running Docker containerized services => each "runnable" application framework part will have its own Docker configuration

1. Framework build process: CI service (Semaphore), source repository (GitHub) & Docker containers, everything automated as much as possible

2. Auto-deploy on build success, for both _staging_ & _production_

3. Reverse Proxy running both production & staging (Apache2 proxy-ing containers)

4. Staging Basic auth (Apache2 accepting Basic Auth of specific port) in order to have a restricted public staging area

5. Internal Mail server setup & testing, from the ground up (skipping 3rd-party services like MailChimp), with a send-only server

6. Easy DB data restore from dump => easy SQL patch upload & run (more important)

7. Daily cron'ed dump backups stored safely w/ logrotate-like limits

8. Easy "static maintenance site" toggle for server "deep" maintenance mode (beyond usual "high-level" DB/app parameter setting for maintenance)

9. Although most operations will be carried out automatically, we'll be using bespoke manual intervention high-level tasks for quick intervention (Capistrano), such as SQL patches upload & execution or quick status checks from the command line


_The resulting simple flow behind the current Build Pipeline setup:_

![Pipeline hi-level graph](images/build_pipeline_hilevel.png)



## Different environments for different goals

**The Idea:**

- To have slightly different environments for the same app, testing new features in advance before actual release: we'll deploy both a `production` and a user-restricted `staging` version of the same application
- Both, "mostly" pointing to the same-named DB ("goggles")
- Coexisting Docker images, containers & services
- Thus => different data volumes
- Staging services, containers and images should have a `staging` tag prefix while production's shouldn't. (Check out `Dockerfile`s & `docker-compose.yml`s for actual naming convention details.)


---


## Key "gotchas"

**[App execution]**
- A Docker-composed service will run the application, the API and the database
- Docker will re-"up" automatically existing containers in case of reboot
- 2 running composed services will be needed: 1 for `production` and 1 for the `staging` area
- A _reverse proxy_ will handle interfacing the web to the 2 running services
- _Staging_ will be accessible on a different port, under _restricted access_

**[Build pipeline]**
- Our [dedicated DevOps Wiki page on Build Pipeline setup](HOWTO-devops-build_pipeline_setup) for more details on all the involved service actors (GitHub, Semaphore, CodeClimate, Docker, ...) and links the various dashboards

**[App deploy]**
- Auto-Deploy shall result only from a _successful builds_ for all environments or deploy stages
- We'll use a dedicated `deploy` user for that
- The build pipeline will connect to the deploy server, update the container images, set the running service as `down`, and re-`up` the services again, rebuilding the containers from the updated images

**[App Assets]**
- Both `production` & `staging` will need _assets:precompile_, which shall be carried out by the build pipeline automatically, just before updating the Docker images
- Some _static assets_ will need to be served directly from the app server running inside the Dockerized application (no 3-rd party cloud assets services for the moment being)

**[Mail server setup]**
- We'll use a _send-only mail server_ given the current application data-flow
- We'll use an MTA (Postfix) installed on the host which we'll interface with the running containers that need to send out e-mails (using `ssmtp` in the container)

**[Postfix <=| SSMTP transport]**
- When using a mail server which is running inside a container, an `ssmtp` running service must be used to transport the email messages to the actual Postfix server through the Docker bridge network
- We'll need to enable the Postfix transport service (in `/etc/postfix/master.cf`) to allow (at least, "plain") connections from `sstmp` for sending out e-mails from the container

**[E-Mail sender user name]**
- Inside the container, We'll need to set `/etc/ssmtp/revaliases` to map the running user (`root`) to the correct resulting address (i.e.: `root:no-reply@master-goggles.org`)

- To complete the resulting address for the outgoing e-mails, we'll need to run `usermod -c 'Goggles Mailer' root` when building the container. (On the host, we can change the comment/complete name field of a user with something like `sudo chfn -f 'Deploy Sysop' deploy`, if `deploy` is the one sending out e-mails)

**[Mail server]**
- Enable TLS on the outgoing `smtp` Postfix service
- Add always `MX`, `TXT/SPF`, `TXT/DMARC` & `TXT/DKIM` records to the DNS setup
- **Don't try to send out to actual recipients email test messages** unless the server setup is somewhat complete otherwise many ISP providers that use sevices like the Barracuda dabase will flag the server IP as a spammer by default: use an online testing service like `mail-tester.com` before sending out actual emails

**[Sending HTML/CSS E-Mails]**
- _Not two Email clients are alike:_ styles need to be inline, tables are mostly a must and, using _margins_, _custom fonts_ or using _most CSS & HTML tricks_ in emails will produce different results. For more on this, see:

  - [Using CSS in HTML Emails: The Real Story](https://css-tricks.com/using-css-in-html-emails-the-real-story/)
  - [Developing mails for GMail](https://www.emailonacid.com/blog/article/email-development/12_things_you_must_know_when_developing_for_gmail_and_gmail_mobile_apps-2/)
  - [Mailchimp CSS support table](https://templates.mailchimp.com/resources/email-client-css-support/)
  - [Mailchimp inliner tool](https://templates.mailchimp.com/resources/inline-css/)
  - [Mailchimp HTML templates on GitHub](https://github.com/mailchimp/email-blueprints): use pre-existing templates to design HTML Emails quickly
