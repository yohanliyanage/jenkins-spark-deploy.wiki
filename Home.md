# Jenkins Spark Deployer

This Jenkins plugin enables you to deploy Apache Spark Applications to Spark Standalone clusters as a post build action. Keeps track of previous deployments and you can use the 'kill' feature to kill the previous submission before deploying a new version of your application.

<table width="200%">
 <tr>
   <td width="50%" align="left"><img style="float: left;" src="http://yohanliyanage.github.io/jenkins-spark-deploy/spark.png"></td>
   <td width="50%" align="right"><img style="float: right;" src="http://yohanliyanage.github.io/jenkins-spark-deploy/jenkins.png"></td> 
 </tr>
</table>
<!--
<div style="clear:both; width:100%">

<img style="float: right;" src="http://yohanliyanage.github.io/jenkins-spark-deploy/jenkins.png">
<img style="float: left;" src="http://yohanliyanage.github.io/jenkins-spark-deploy/spark.png">
<div>
-->
## Features
* Support for custom Spark Configuration options.
* Kill previous submissions option - Allows you to kill your last submission automatically before deploying the new version 
* Fail build on unsuccessful deployments feature.
* A verbose mode, which prints out requests / responses for easier debugging when things doesn't work as expected.

## Installation
TBD

## Screenshots
![Options](http://yohanliyanage.github.io/jenkins-spark-deploy/spark-deploy-options.png)

## Notes
* Spark on YARN and Mesos are not supported yet.