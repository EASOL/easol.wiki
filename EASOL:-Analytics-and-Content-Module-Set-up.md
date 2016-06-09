### Analytics environment set-up

a) Request the API Credentials

Request for a combination of `API URL / API KEY / API PASS` and place them into `Management -> System` section of EASOL Dashboard

b) Hash emails

Emails in Analytics Database are hashed in order to keep them anonymous. To have a quick ability of retrieving data associated with emails in EASOL Dashboard, they have to be hashed too. The path to trigger the script is `/cron/create_hashes`. This function will take a while to process, so the server should be able to run it without timing out. In case if the server can't handle the load, this script can be run a few times (each time less time will be required to finish it), as the indicator of success "Done" will be outputted.  

### Google Extension Set-up
The following repository should be deployed on a local machine - https://github.com/EASOL/analytics-chrome (Simplified process: a) `npm install -g gulp bower` b) `npm install && bower install`
b) Open `/app/config/staging.js` (or create a new environment file with any desired title). Set-up the following variables:
 - `analytics.base_url` and `analytics.org_api_key` for Analytics API set-up.
 -  `content.base_url` in order to have proper EASOL Dashboard Instance connected. 
 - `content.domains_whitelist_url` - A link to a text file with white-listed URLS (separated with the line breaks), which should be tracked. 
c) `gulp config --env=staging`
d) `gulp package`
e) The generated .crx file will be placed into `/bin` directory