1. Install MongoDB (https://www.mongodb.com/download-center?jmp=nav) : By default this application is configured to connect Mongodb at default 27017 port. In case you decided to run mongo on different port, you you will have to change port configuration of the application.
 * It is recommended to install a visual client of MongoDB for easy operation. For me Robomongo (https://robomongo.org/) worked well.
2. Install Node.js (https://nodejs.org/en/download/)
3. Install Python (https://www.python.org/downloads/) : Make sure you install Python with "pip". You will have to install following python modules:
    a. pymongo (http://api.mongodb.com/python/current/installation.html)
    b. pandas(http://pandas.pydata.org/pandas-docs/stable/install.html)
    c. statsmodels (http://statsmodels.sourceforge.net/devel/install.html)

Once you complete all installation, Start mongoDB and open your OS command prompt and switch to "~mediamixmodeling/reportinsterface/mmmdash". Execute following commands 
a. Update all node dependencies 
   $npm install
b. Run Application
   $npm start
