Procedure to reset a system build and update the software to the current (or a test) version.
This procedure assumes that the base OS and application software has been installed and configured.

|  NOTE: This will destroy the database and any data collected. |
| -------- | 
| If you need entries from the database or a log file, save them before performing these steps. |

Procedure assumes a git clone of the project exists in the ```~/piclinic``` folder.

# Get the current software

1. ```cd ~/piclinic/web``` 
1. Do a ```git pull origin master``` to get the current app files.<br>You can also do a  ```git pull origin <release>``` where <release> is the tag of the specific release build.
    * Note that if this displays an error message like ```Please commit your changes or stash them before you merge.```, try this command, ```git reset --hard HEAD``` and then try the git pull command again.
1. Archive and clear any log files in the  ```/var/log/piclinic``` folder
2. Empty and, if necessary, recreate the image folder ```/var/local/piclinic/images``` and ```var/local/piclinic/deleted``` **(NOTE: ```images``` and ```deleted``` are not currently used in the piClinic Console)**
  * ```sudo cd /var/local/piclinic/```
  * ```sudo rm -R *```
  * ```sudo mkdir images```
  * ```sudo mkdir deleted```
  * ```sudo mkdir downloads```
  * ```sudo chown -R www-data:www-data *```
  * ```sudo chmod -R 750 *```
3. Empty and reload the ```/var/www/html``` folder:
  * assumes the ```/var/www/pass``` folder is current
  * ```sudo cd /var/www/html```
  * ```sudo rm -R *```
  * ```sudo cp -R ~/piclinic/www/html/* .```
  * ```sudo chown -R www-data:www-data *```
  * ```sudo chmod -R 750 *```
  * to update the download scripts:
  * ```sudo cd /var/www/scripts```
  * ```sudo rm -R *```
  * ```sudo cp -R ~/piclinic/www/scripts/* .```
  * ```sudo chown -R www-data:www-data *```
  * ```sudo chmod -R 750 *```
4. Create/reset the database
  * ```cd ~/piclinic/sql```
  * ```sudo mysql -uroot -pPASSWORD < piclinic.sql```
  * ```sudo mysql -uroot -pPASSWORD < icd10.sql```
  * The following steps are used only on development systems
  * ```sudo mysql -uroot -pPASSWORD < TestClinics.sql```
  * ```sudo mysql -uroot -pPASSWORD < TestUsers.sql```
  * ```sudo mysql -uroot -pPASSWORD < 100Patients.sql```
4. Prompt to install test data **NOTE: This is not supported in the piClinic Console, yet**
  * ```cd ~/CTS/tools```
  * ```python3 create-patients.py <PT ID prefix string> <number of patients to create>```
  * ```python3 create-visits.py <number of history days> <number of visits per day>```
  * ```python3 create-admits.py <number of patients currently in the clinic>```