# CI with Travis

#### Now the CI is automatically done by Travis. Config is in travis.yaml
* mvn clean package -DskipTests=true -Dmaven.javadoc.skip=true

#### Url for Travis 
* https://travis-ci.com/ThreesomeInc/health-diet/builds
* In github readme, it already linked and able to show the CI status

#### Practise
After each commit, we should check in github readme travis icon, enable it is in "passing" green status. Otherwise, we should go to travis to check the build log and fix the issue which caused build fail.

# CD base on Jitpack

## REST way
### Step 1. mark release tag in github and ensure the related version stored in JitPack
* Firstr, mark/update the version in pom.xml and ensure it pass the CI build
* Then, go Github repo -> release -> "Draft a new release", tag version its better to align with the version in pom.xml, (said v0.1.0) and list the major function/change included in this release

Once created this release tag, Jitpack would be trigger automatically to store related jar
* Jitpack: https://jitpack.io/#ThreesomeInc/health-diet
* Jar path: https://jitpack.io/com/github/ThreesomeInc/health-diet/v0.1.0/health-diet-v0.1.0.jar

### Step 2, deploy
#### Automatical way
check whether the release you've created shows up here and the build has been finished
https://jitpack.io/com/github/ThreesomeInc/health-diet

replace the specific release number below to deploy, e.g., your release is v0.1.0
https://kidneyhealty.com.cn/deploy?release=v0.1.0

or just simply type latest and it will download the latest release to deploy
https://kidneyhealty.com.cn/deploy?release=latest

wait till it returns the successful response.

## Manual way
login to server and run script for deploy right version
* Go server right path, and wget the package from jitpack. Said "wget https://jitpack.io/com/github/ThreesomeInc/health-diet/v0.1.0/health-diet-v0.1.0.jar"
* Create softlink to let health-diet.jar point to our health-diet-v0.1.0.jar (as the stop/start script now only reading health-diet.jar)
* Call the stop/start script to bring up the new Jar

## Reminder
* For production, its risky to keep the deploy service up. So please ensure to comment out the nginx config for /deploy entry (and restart nginx of course) when move to production. And using manual way to deploy when necessary.
* Deploy tool would be close source. Binary file is deployed to server and free feel to make use of it. Its easy to change the config for deploy path when move it for different environment.






