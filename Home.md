Wonderwall is a step-by-step project to create a video wall.

The (baby) steps are:

1. Create a [[GitHub repo|Create GitHub Repo]];
2. `clone` locally and then create a [[minimal deployable web page|Create Deployable Web Page]];
3. Next, it is time to make a [[minimal deployable web application|Create Deployable Web App]];
4. Having used [webpack](http://webpack.github.io/), let's use one of its best capabilities - let's [[add hot module reloading|Add Hot Module Reloading]];
5. Now that development can be rapid, let's make sure we [[add some basic acceptance tests|Add Acceptance Test Framework]].
6. No unit tests..? Well our app is so simple as to be almost untestable.  So now time to take a big step towards towards a web application - [[introducing React|Introducing React]].
7. Looking good!  But have you seen the size of our 'Hello World' app? 700kB+! Time to [[configure the production build|Configure Production Build]]
8. Ok, down to 155kB.  Still a lot of bits to simply say hello.  So, time to exercise React, but before we do start creating a real web app, we had better [[add a unit test framework|Add Unit Test Framework]]
9. Now we have the confidence of regression tests we can start making a functional app.  Let's [[introduce routing|Introducing Static Routing]].
10. Routing now works - as long as the app is deployed on the root domain.  As wonderwall is a learning exercise, let's make life harder for ourselves and enable [[deploying to a subdomain|Deploying to a Subdomain]].
11. Good, _almost_ ready for real functionality.  But before this, we should protect ourselves - time to add [[authentication and authorisation|Adding Authentication and Authorisation]]...


**Next Steps**
* state
* finally - a video!