## Install the following in separate directiries
Install galaxy
```
git clone https://github.com/galaxyproject/galaxy.git
cd galaxy
git checkout tags/v17.05
sh run.sh (first time doing this will take a while)
```
Install JBrowse
```
git clone https://github.com/GMOD/jbrowse.git
cd jbrowse
./setup.sh
```
Install JBrowse Server
```
git clone https://github.com/GMOD/jbserver.git
npm install
npm install bower -g
cd jbserver
./setup.sh
```
## Install JBlast
From the jbrowse directory, install JBlast module:
```
cd jbserver
npm install jbh-jblast
```

## Prepare Galaxy for JBlast
Launch Galaxy `sh run.sh`
Galaxy URL: `http://localhost:8080`

### Create A New User
Register a new user (*Menu: Login or Register --> Register*)

### Create a Galaxy API key
Generate and API key (**Menu:** *User-->Preferences-->Manage API Key, Create New Key*)

### Modify config.js
From the jbrowse directory, edit config.js. Add add the Galaxy & JBrowse paths, and Galaxy API key:
```
	module.exports = {
	  jbrowse: {
	    galaxy: {
	      galaxyPath: '/var/www/html/3galaxy',
	      galaxyAPIKey: 'b00dcb62559547fcf7c455699e37d6b1'
	    },
	    jbrowsePath: '/var/www/html/3jbrowse/'
	  }
	}
```

### Setup Galaxy Tools
Run this from the jbrowse directory:
```
./jbutil --setuptools`
npm install -g jblast-simtools
```
**Restart Galaxy** (^C from shell, then `sh run.sh`)
### Setup NCBI Blast tools from Galaxy Toolshed
1. Menu: Admin
2. Search ToolShed..., in the main panel click "Galaxy Main Tool Shed"
3. type "ncbi blast", this will find a list of tools
4. select "ncbi_blast_plus" and then click "Install to Galaxy"
5. When it asks for "Add new tool panel" enter "NCBI Blast +"
* You may have to do steps 1-5 several times to complete the installation of all the dependencies. (maybe up to 5 times, for some reason.) 



### Give the user Admin privilages
Using the user email that was initially created, edit the galaxy.ini file in the galaxy/config directory. Add the following line:
```
admin_users = billybob@gmail.com
```
### Prepare BLAST Database
* A sample blast database (HTGS) at: https://berkeley.box.com/s/t5vqmgpnvc3g48m9lmjwe437s7i3fdna
* Download and unpack this (about 6GB)
* Setup database path `./sbutil --blastdbpath <path>` (this will require restarting Galaxy to take effect)
* For reference, more stock blast databases can be found here: `ftp://ftp.ncbi.nlm.nih.gov/blast/db/`


From the jbrowse directory:
```
./jbutil --blastdbpath <path to blast database>`
```

Restart galaxy server (sh run.sh)

This setups up galaxy with galaxy.ini, and Jblast simulation tools, creates Jblast Tools in the Galaxy sidebar.
`npm install jblast-simtool -g`
`./jbutil --setuptools`

Restart Galaxy

This setup sample workflows and are examples of how the workflow should be configured
`./jbutil --setupworkflows (optional - for demos)`

This copies a sample index.html file to the jbrowse directory (making a backup of the original)
`./jbutil --setupindex`

This will create a new history if historyName is defined, defaults is "Unnamed history"
`./jbutil --setuphistory (optional)`


