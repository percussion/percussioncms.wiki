You can follow the same installation process from the 5.3-8.1 upgrade doc [here](https://github.com/percussion/percussioncms/wiki/PercussionCM1Upgrade).

Note:  After upgrading the DTS service to version 8.1, you will need to update the allowed origins to include a list of all sites that will use this DTS.
* Open the perc-security.properties under the Deployment/Server/conf/perc/ folder
* Remove the asterisk in the allowed origins (CORS) property
* Replace it with a comma separated list of your website urls