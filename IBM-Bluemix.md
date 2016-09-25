# Deploy Springboot based application into Bluemix 
- http://ryanjbaxter.com/2015/02/02/deploying-spring-boot-apps-to-bluemix-with-spring-cloud-connectors/  
# Build REST API with Springboot
http://ryanjbaxter.com/2014/12/17/building-rest-apis-with-spring-boot/ 
# RESTful API -
http://www.restapitutorial.com/ 
# Common Application Properties of Springboot  
http://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html  
# Cloudfoundary CLI document page link
http://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html
# Bluemix Documentation
https://new-console.ng.bluemix.net/docs/services/MobileQualityAssurance/index.html#mqags003
### https://bluemix.net takes you to the default page
CF commands
cf l  (login)
cf t 
cf a
cf app
cf p
cf s (show service info)
cf cs (create service)
cf ds (delete service)
cf bs (bind service)
cf st (start app)
cf sp (stop app)
cf d (delete app)
cf scale (scale app)
cf logs (show logs)
cf help
cf help <command>
cf l -a https://api.ng.bluemix.net -u <username> -p <password> -o <email> -s dev
cf marketplace (shows all the services available in the bluemix)

# Deploying your app with the command line interface

Last updated: 24 February 2016

You can use the command line interface to deploy and modify applications and service instances.

Before you begin, install the Cloud Foundry and IBM® Bluemix® command line interfaces.

Download Cloud Foundry command line interface Download IBM® Bluemix® command line interface

Restriction: The command line tools are not supported by Cygwin. Use the tools in a command line window other than the Cygwin command line window.

After the command line interfaces are installed, you can get started:

    Download your starter code.

    Download starter code

    Extract the package to a new directory to set up your development environment.

    Change to your new directory.

    cd your_new_directory

        Make changes to your app code as you see fit. We suggest making sure the app runs locally before you deploy it back to IBM® Bluemix®.

        One file you should take note of is the manifest.yml file. When deploying your app back to IBM® Bluemix®, this file is used to determine your application’s URL, memory allocation, number of instances, and other crucial parameters. You can read more about the manifest file in the Cloud Foundry documentation.

    Connect to IBM® Bluemix®.

    bluemix api https://api.ng.bluemix.net

    Log in to Bluemix.

    bluemix login -u ravi.s.singh@in.ibm.com -o ravi.s.singh@in.ibm.com -s dev

    Deploy your app to Bluemix. For more information about cf push command, see Uploading your application.

    cf push "RS-NodeApp"

    Access your app by entering the following URL into your browser:

    RS-NodeApp.mybluemix.net
***
## Bluemix online course links
https://developer.ibm.com/courses/
https://www.ibm.com/developerworks/learn/java/index.html
https://www.ibm.com/developerworks/learn/cloud/index.html
https://developer.ibm.com/courses/all-courses/cloud-app-developer-cert-prep/
https://developer.ibm.com/courses/all-courses/optimize-java-apps-on-ibm-cloud/
https://developer.ibm.com/courses/