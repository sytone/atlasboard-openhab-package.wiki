

* Install Node.js <https://nodejs.org/en/download/>
* Install Python <https://www.python.org/downloads/>
* Install Visual Studio Express if on windows to deal with python C++ compile

Install Atlasboard by opening the npm console and running the following command.
``` 
npm install -g atlasboard 
```
NOTE: Add --msvs_version=2015 to the command above if you are running Visual Studio Community 2015 edition. Its free so use it!

ANOTHER NOTE: If you get path to long on windows do the following. 
	
> 1. Open notepad in Administrator mode. 
> 2. Go to location [nodejs installation directory]\node_modules\npm
> 3. Open file "npmrc" and change prefix=c:\npm 
> 4. Save the file.
> 5. Ensure that c:\npm is in your path. 

Navigate to the directory you want the dashboard in and run the command to create the new dashboard. 
``` 
atlasboard new cooldashboardname 
```
Change to the root of the new dashboard and get this repo as clone. This creates a directory under packages called openhab.
```
cd cooldashboardname
git clone https://github.com/sytone/atlasboard-openhab-package.git packages/openhab
```
Start the Dashboard on the port you want (3333 below)
```
atlasboard start 3333
```

Open a browser and navigate to [http://localhost:3333/](http://localhost:3333/)