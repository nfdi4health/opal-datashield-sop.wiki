# Standard Operating Procedure for Installation and Configuration of Opal DataSHIELD in NFDI4Health

![nfdi4health](https://github.com/nfdi4health/opal-datashield-sop/assets/104575409/34b74a6e-dc43-42b0-a6bb-fc0f1fb9f231)
![MDC_logo_V1_RGB-blau](https://github.com/nfdi4health/opal-datashield-sop/assets/104575409/61fda7d1-e589-4c93-863b-5971f405b0c6)


**NFDI4Health (National Research Data Infrastructure for personal health data)**, _T3.7 and T4.3 “Distributed data analysis infrastructure”_

**DFG project number: [442326535](https://gepris.dfg.de/gepris/projekt/442326535?language=en)**

**Authors:**
Konstantinos Tzanakis,
Sofia Maria Siampani,
Carolina Schwedhelm,
Katharina Nimptsch,
Tobias Pischon

**Contact person:**
Konstantinos Tzanakis (Konstantinos.Tzanakis@mdc-berlin.de)

**Affiliation:**
Molecular Epidemiology Research Group, Max Delbrück Centrum for Molekulare Medizin, Berlin, Germany
(Epidemiologie@mdc-berlin.de)

**Version:**
3.1

**Last updated:**
06.11.2026


***

## Introduction

This is the Standard Operating Procedure (SOP) for Installing and Configuring Opal/DataSHIELD for the NFDI4Health consortium. It is based on an earlier version that was developed within the ENPADASI consortium by DIfE. An online version can also be found at [https://github.com/nfdi4health/opal-datashield-sop/wiki](https://github.com/nfdi4health/opal-datashield-sop/wiki).

Opal is a data management application that is integrated with R. It is implemented with DataSHIELD (a series of R packages) which allows for federated statistical data analysis across multiple studies without sharing and disclosing any individual-level data. 

There is an online demo version of Opal which you can try as a playground under [https://opal-demo.obiba.org/](https://opal-demo.obiba.org/). This test server resets at the end of every day and undoes any changes. In addition, there is also a demo version of DataSHIELD under [https://www.obiba.org/webDS/#/](https://www.obiba.org/webDS/#/) you can try for example analysis which connects to the aforementioned opal demo server.

If needed, you can find the official Opal documentation here: [https://opaldoc.obiba.org/en/latest/](https://opaldoc .obiba.org/en/latest/). 
For troubleshooting and addressing software issues you can go here: [https://groups.google.com/g/obiba-users](https://groups.google.com/g/obiba-users) or [https://github.com/obiba/opal/issues](https://github.com/obiba/opal/issues). 

This SOP is for internal use within NFDI4Health and will get updated with the progression of NFDI4Health. If you have any feedback for the SOP or require support, please contact [Konstantinos.Tzanakis@mdc-berlin.de](mailto:Konstantinos.Tzanakis@mdc-berlin.de).

OBiBa software are open source and made available under the GPL3 licence. OBiBa software are free of charge.

**The work presented herein was made possible using the OBiBa suite ([www.obiba.org](http://www.obiba.org/)), a software suite developed by Maelstrom Research ([www.maelstrom-research.org](http://www.maelstrom-research.org/)) and Epigeny ([www.epigeny.io](http://www.epigeny.io/))**


## Installation and Configuration of Opal/DataSHIELD
### Server Hardware Requirements

The following server hardware requirements need to be met:

Recommended Operating system: RedHat/CentOS

- Recent server-grade or high-end consumer-grade processor
- 8GB or more disk space
- 4GB or more RAM

Since every institute has their own hardware preferences/requirements, we present the following options based on the official Opal documentation[^1],[^2]:

1)	Installation using Docker
2)	Native installation
    - Debian package installation (Linux based operating systems) or
    - RPM package installation (Red Hat Linux based operating systems) 

Both options are fine for the Federated Analysis to take place but we recommend that you choose the option that best meets your institute’s security needs.

The person who is setting up Opal/DataSHIELD needs to have administrative rights on the server(s). 


### External Access to Opal/DataSHIELD

To enable federated analyses using DataSHIELD, the Opal server must be accessible to authorized researchers from outside the data-holding organisation's (DHO) internal network. This requires a secure network configuration that allows external HTTPS connections while protecting the institution's internal infrastructure and sensitive data.

The configuration should be coordinated with the institution's IT department and follow its security policies. Where appropriate, external access can be provided through a demilitarised zone (DMZ), a network segment that separates externally accessible services from the internal institutional network.

Two possible configurations are:

1) HTTPS through a reverse proxy (recommended): A reverse proxy server (e.g., NGINX or Apache[^5]) handles incoming HTTPS connections and forwards requests to the internal Opal server via HTTP or HTTPS. This allows the institution to manage TLS certificates, control external access and keep the Opal server from being directly exposed to the internet. If HTTP is used internally, communication between the reverse proxy and Opal must remain within a trusted, protected network.

2) Direct HTTPS access: Alternatively, Opal can be configured to handle HTTPS connections directly, without a separate reverse proxy. This requires a valid TLS certificate, which may be issued by the institution's certificate authority or a public certificate authority such as Let's Encrypt. Certificate renewal and secure HTTPS configuration must be maintained by the institution.

For further information, please refer to the official Opal configuration documentation, particularly the section on reverse proxy configuration at [https://opaldoc.obiba.org/en/latest/admin/configuration.html#reverse-proxy-configuration](https://opaldoc.obiba.org/en/latest/admin/configuration.html#reverse-proxy-configuration).

**Important**: Before enabling external access, the DHO should consult its IT department to ensure that the configuration meets institutional security requirements. Only necessary services and ports should be externally accessible; databases, Rock and internal administration services should remain protected.

### Installation using Docker

OBiBa is an early adopter of the Docker technology, providing its own images from the Docker Hub repository. The Docker platform runs natively on Linux (on x86-64, ARM and many other CPU architectures) and on Windows (x86-64). For maintenance purposes we recommend a Docker installation but before proceeding with this option, make sure that this technology matches your institute’s security needs[^6]. 

#### Docker Image Installation

1)	Install Docker[^7]. 
2)	Open a text editor (e.g. Notepad) on your machine and paste the following: 
```
services:
  opal:
    image: obiba/opal:latest
    networks:
      - opal-postgres
    ports:
      - "8880:8080"
    depends_on:
      - rock
      - postgresconfig
      - postgresdata
    environment:
      - OPAL_ADMINISTRATOR_PASSWORD=${OPAL_ADMINISTRATOR_PASSWORD}
      - POSTGRESCONFIG_HOST=postgresconfig
      - POSTGRESCONFIG_DATABASE=opal_config
      - POSTGRESCONFIG_USER=opal
      - POSTGRESCONFIG_PASSWORD=${POSTGRESCONFIG_PASSWORD}
      - POSTGRESDATA_HOST=postgresdata
      - POSTGRESDATA_DATABASE=opal
      - POSTGRESDATA_USER=opal
      - POSTGRESDATA_PASSWORD=${POSTGRESDATA_PASSWORD}
      - ROCK_HOSTS=rock:8085
    volumes:
      - opal-home:/srv
  postgresconfig:
    image: postgres:18
    networks:
      - opal-postgres
    environment:
      - POSTGRES_DB=opal_config
      - POSTGRES_USER=opal
      - POSTGRES_PASSWORD=${POSTGRESCONFIG_PASSWORD}
    volumes:
      - opal-config:/var/lib/postgresql
  postgresdata:
    image: postgres:18
    networks:
      - opal-postgres
    environment:
      - POSTGRES_DB=opal
      - POSTGRES_USER=opal
      - POSTGRES_PASSWORD=${POSTGRESDATA_PASSWORD}
    volumes:
      - opal-data:/var/lib/postgresql
  rock:
    image: obiba/rock:latest
    networks:
      - opal-postgres
    volumes:
      - rock-home:/srv

volumes:
  opal-home:
  opal-config:
  opal-data:
  rock-home:

networks:
  opal-postgres:
    name: opal-postgres
```

**Important:** The above Docker Compose configuration is based on the official OBiBa Opal documentation and provides an initial Opal/DataSHIELD environment. Before using it with individual-level health data, you must adapt the configuration to your institution's infrastructure and security requirements, particularly regarding HTTPS, network access, authentication and data storage.

3)	Reference this [https://opaldoc.obiba.org/en/latest/admin/installation.html#docker-image-installation](https://opaldoc.obiba.org/en/latest/admin/installation.html#docker-image-installation) to check all environment variables. Adjust the values, making sure, you are using strong passwords. The password must contain at least 8 characters, with at least one digit, one upper case alphabet, one lower case alphabet, one special character (which includes @#$%^&+=!) and no white space.
4)	Save the file as “docker-compose.yml” and run the following command on the command line in the directory where the file is stored.
```
docker compose -f docker-compose.yml up -d
```
This downloads the required images and starts Opal, PostgreSQL and Rock.

5) Before using Opal in production, configure HTTPS with a valid TLS certificate according to your institution's IT security requirements. This can be achieved through an institutional reverse proxy (e.g., NGINX or Apache[^5]) or by configuring HTTPS directly in Opal.
6)	Now Opal is ready for the first login. In this specific example for local testing, the Opal’s administrative web interface can be accessed with any modern web browser by addressing:
```
http://localhost:8880
```

7)	The first site you will see is the login page. Sign in with ‘administrator’ as username and the Opal password you set previously.
8)	Go to “Administration” > “Databases” and confirm that the databases are successfully configured and connected.
9)	Go to “Administration”>”DataSHIELD” and confirm that “dsBase” is installed. The initial set up is now complete.

#### Easy-opal Installation

Easy-opal is a python-based command-line tool to deploy and manage OBiBa Opal environments with Docker. Please, also refer to the documentation of easy-opal under [https://github.com/isglobal-brge/easy-opal](https://github.com/isglobal-brge/easy-opal).

1) After installing Docker, you can simply install easy-opal using one of the below commands:
```
# With uv (recommended)
uv tool install easy-opal

# With pipx
pipx install easy-opal

# With pip
pip install easy-opal
```

2) In order to set it up you can simply execute below command and follow the interactive wizard that walks you through every step:
```
easy-opal setup
```

For scripting or CI/CD, pass everything as flags to skip the wizard entirely, i.e.:
```
easy-opal setup \
  --stack-name my-opal \
  --host localhost \
  --port 8443 \
  --ssl-strategy self-signed \
  --password "MyPassword123" \
  --yes
```

**Important:** Before deploying Opal in a production environment, make sure to determine the appropriate presets as well as HTTPS and SSL certificate configuration according to your institution's infrastructure and security requirements.

3)	Now Opal is ready for the first login. In this specific example for local testing, the Opal’s administrative web interface can be accessed with any modern web browser by addressing:
```
https://localhost:8443
```
4)	The first site you will see is the login page. Sign in with ‘administrator’ as username and the Opal password you set previously.
5)	Go to “Administration” > “Databases” and confirm that the databases are successfully configured and connected.
6)	Go to “Adminstration”>”DataSHIELD” and verify that “dsBase” is installed. The initial set up is now complete.

##### Upgrade

Change the docker image version and restart the docker container. If the opal-home directory was mounted in user space, it will be reused.

### Native Installation
#### Server Software Requirements

1)	Install Java 21 if it’s not already installed. For installing JDK 21 for your operating system, reference: [https://www.oracle.com/java/technologies/downloads/?er=221886#java21](https://www.oracle.com/java/technologies/downloads/?er=221886#java21).
2)	Install and configure the database[^3] : Opal uses a database for storing data. Currently the supported SQL database engines are MySQL, MariaDB and PostgreSQL. Here we are suggesting MySQL >= 5.5.x but the other supported databases also work.
    - Reference for installing MySQL based on your operating system: [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/).
    - For Post-installation Set up and Testing follow this: [https://dev.mysql .com/doc/mysql-installation-excerpt/5.7/en/default-privileges.html](https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/default-privileges.html)
    - Create the databases: A fully operational Opal server requires to have at least two different databases registered for identifiers mapping storage and data storage (at least one is required).
      - Log into the database shell with the root password you set before:
        ```
        sudo mysql -u root -p
        ```
      - After successful login you will see the database prompt and can continue the set up.
        ```
        mysql>
        ```
      - Write these commands one by one in the database prompt in order to create the databases and user required by Opal.
        ```
        CREATE DATABASE opal_data;
        CREATE DATABASE opal_ids;
        CREATE USER 'opal'@'localhost' IDENTIFIED BY '<opal- user-password>';
        GRANT ALL ON opal_data.* TO 'opal'@'localhost'; 
        GRANT ALL ON opal_ids.* TO 'opal'@'localhost'; 
        FLUSH PRIVILEGES;
        QUIT;
        ```
3) Install R >= 4.x: Reference this for installing R and recommended packages (r-base, r-dev) based on your operating system: https://cran.r-project.org/.

#### Installation of Opal & Rock (R Server configured for Opal)

4)	Install Opal and Rock[^4]. For Rock, both Java and R must be installed on the same host.
    - For Debian: [https://www.obiba.org/pages/pkg/](https://www.obiba.org/pages/pkg/)
    - For RPM package installation: [https://www.obiba.org/pages/rpm/](https://www.obiba.org/pages/rpm/)

You will be asked to set a strong password, which is needed later to login as administrator into Opal’s web UI. The password must contain at least 8 characters, with at least one digit, one upper case alphabet, one lower case alphabet, one special character (i.e. @#$%^&+=!) and no white space.

#### Configuration

5)	Edit OPAL_HOME/conf/opal-config.properties to match your server needs: [https://opaldoc.obiba.org/en/latest/admin/configuration.html](https://opaldoc.obiba.org/en/latest/admin/configuration.html). 
6)	Configure secure external access according to the institution's IT security requirements, either through a reverse proxy (e.g., NGINX or Apache[^5]) or by configuring HTTPS directly in Opal using a valid TLS certificate.
7)	Now Opal is ready for the first login. The Opal’s administrative web interface can be accessed with any modern web browser by addressing:
    ```
    https://<host>:8843
    ```
8)	The first site you will see is the login page. Sign in with ‘administrator’ as username and the Opal password you set previously.

<img width="598" height="488" alt="1" src="https://github.com/user-attachments/assets/f0a3a87d-a7dd-4b17-ae5f-c81f2f8ac920" />

##### Database Configuration

9)	Go to “Administration” > “Databases”. In the "Identifiers Database" section, click on "Register" and select the database type that you set up (“SQL” or “MongoDB”). Input information for the database: provide the name of the database along with connection information (URL, username, and password) and save the settings. Do the same for the “Data Databases”. Upon successful configuration a notification in blue box appears.

<img width="499" height="326" alt="3" src="https://github.com/user-attachments/assets/d309d4ff-ad52-4512-95bf-2bf426802127" />
<img width="500" height="579" alt="2" src="https://github.com/user-attachments/assets/0b8ee33f-6348-4c1d-9081-995e5cccb8fc" />

##### Upgrade

If you installed Opal via the Debian package, you may update it using the command:
```
apt-get install opal
```
If you installed Opal via the RPM package, you may update it using the command:
```
yum install opal-server
```

### Installing DataSHIELD packages

1) After the installation and configuration is complete, depending on the installation method please go to 
```
https://<host>:port 
```
and sign in with ‘administrator’ as username and the Opal password you set previously.

<img width="598" height="488" alt="1" src="https://github.com/user-attachments/assets/f0a3a87d-a7dd-4b17-ae5f-c81f2f8ac920" />

2) Go to “Adminstration”>"General Settings" and edit the configuration section. Enable the "Allow R packages management" and click "Save".

3) Go to “Adminstration”>”DataSHIELD”. Click on “Install”>"Install R package". Currently, two installation options are available: via CRAN (a.) or GitHub (b.). Choose the “CRAN” option and enter dsBase in the package name field. The dsBase package should be installed by every Data Holding Organisation (DHO), as it provides the core server-side functionality required for DataSHIELD analyses. Additional DataSHIELD packages may be required depending on the planned analyses. In such cases, data analysts will contact the respective DHOs and request the installation of the necessary packages. Click “Install” and wait for the installation to complete. In case a docker installation was performed then the dsBase package is already listed in the packages list. 

<img width="969" height="360" alt="4" src="https://github.com/user-attachments/assets/db8d80ce-a0c6-43f3-87b6-41736656d0ae" />

4) After the installation of the package go to “Adminstration”>”DataSHIELD” in the profiles section and make sure that the default profile is activated. In the settings section below, you should be able to see a list with the aggregate functions. In case they are not visible, click on the initialize button, select all the packages that will get their methods and options applied to this profile and click on "Initialize". The aggregate functions are now visible.

#### Troubleshooting

In case you install an R package via the opal UI and succeeds but the package does not appear on the list in Administration → Packages:

1. check R logs in administration→ R and /var/log/rock/Rserve.log. It is very likely that cmake package is missing and needs to be installed manually on the server with sudo apt install cmake. Please, check for other packages that may also be missing: i.e.: sudo apt install libuv1-dev
2. Restart the daemon: sudo systemctl daemon-reload
3. Restart rock and opal: 
sudo systemctl restart rock and sudo systemctl restart opal

## Importing the dataset
After the harmonization process, you will end up having two files:

1.	a data dictionary in an xls/xlsx format e.g. STUDYNAME_PX_DD.xlsx
2.	a harmonized dataset in a CSV format e.g. STUDYNAME_PX_harmonized.csv

### Creating a project
In Opal, a project is a workspace for managing data. It is required to create a project before importing data into Opal.

1)	Go to the “Projects” page.
2)	Click on the “+” button. 
3)	In the “Add Project” popup window:
    - Enter the name of the project “NFDI4Health”
    - Select name of database created by the installation for default storage.
    - Optionally enter the project title and description
    - “ADD” the project.

<img width="539" height="719" alt="5" src="https://github.com/user-attachments/assets/677688d3-e68c-44a5-a6aa-973f53c1cd2b" />

### Uploading the dataset and data dictionary

4)	These two files need to be uploaded before they can be imported. For that purpose, Opal has a "file system" where the data files can be uploaded. From the "Dashboard" page, click on "Files": Navigate to the projects/NFDI4Health directory. Click on the "Upload" button; this will open an "Upload" window which allows you to select a file to upload from your computer. Click on "Choose File" and select the data dictionary (STUDYNAME_PX_DD.xlsx) and the dataset files(STUDYNAME_PX_harmonized.csv). Once done, click on the "ADD" button. 

<img width="1154" height="681" alt="6" src="https://github.com/user-attachments/assets/eb3bbe46-ebb6-413c-8a78-db10bc5eab04" />

### Importing the dataset
5)	Go to this project’s table section on the left sidebar.
6)	Click on “+”, select “Add/update some tables” and click the "select" button of the pop up window.

<img width="1462" height="708" alt="7" src="https://github.com/user-attachments/assets/b0b44c46-44e4-4a1a-b2ed-c71b0fc09941" />

7)	In the popup window:
    - Choose the previously uploaded dictionary file STUDYNAME_PX_DD.xlsx by ticking the checkbox to the left of the file name and click on “SELECT” and then "ADD". 

<img width="966" height="415" alt="8" src="https://github.com/user-attachments/assets/d82b6ea8-083d-4e80-b79e-240ff16ec899" />

The imported data dictionary should appear now in the project’s table section. 

8)	Click on “Import” in tables section and "Import from file"

<img width="1159" height="437" alt="9" src="https://github.com/user-attachments/assets/2f37e75d-2ddc-40c2-8dd3-d64ff9a31b62" />

9)	In the “Import Data” pop-up window:
	- Select CSV data format and click on "CONTINUE".
	- Choose the previously uploaded CSV data file (STUDYNAME_PX_harmonized) by ticking the checkbox to the left of the file name and click on “Select”.

<img width="1180" height="657" alt="10" src="https://github.com/user-attachments/assets/06627636-a11f-4637-b45a-22febc02d8a0" />

   - Enter the name of the table (STUDYNAME_PX) in destination table and click on “CONTINUE”. Please, make sure that the destination table name is the same as the table name that is indicated in the list of the tables in the Name column (Tables -> Dictionary -> Name) and that you have indicated the correct Field separator.

<img width="744" height="743" alt="11" src="https://github.com/user-attachments/assets/c7ee2036-9c61-43cd-bc0b-9400263adb95" />

- "Preview" the data and ensure that the value type column is not Text.

<img width="744" height="743" alt="12" src="https://github.com/user-attachments/assets/e6b3ff50-f1d5-4540-81e6-bd42d70435c4" />

  10) Data importation is completed. Check for the green status. You can see the data by clicking on the table.
     
<img width="1166" height="401" alt="13" src="https://github.com/user-attachments/assets/eecf556b-c2eb-4d80-95be-39400015e9ca" />

## Creating Users and Setting DataSHIELD permissions
### Creating an Opal user
Once your harmonized dataset is imported, the researchers have to be given permissions for performing federated analysis.

1. Open Opal web interface and login as administrator, 
2. Go to the “Administration” page, and click on “Users and Groups” section,
3. Click “Add User” and select “Add user with password”.

<img width="798" height="339" alt="14" src="https://github.com/user-attachments/assets/7838ceed-cc64-4438-9024-061a3b54d6aa" />

4. Enter a login name, the password and optionally a group name the user will be a member of (if the group does not exist a new one will be created), and save. The password must be at least 8 characters long, including one digit, one uppercase letter, one lowercase letter, one special character (e.g., @#$%^&+=!), and no white space.

<img width="504" height="375" alt="15" src="https://github.com/user-attachments/assets/1770cda0-8930-4c8e-bea3-aaa9ec96512f" />

To add more users, repeat the steps above.

### Setting DataSHIELD permissions
The users have to get access to functions provided by DataSHIELD. Take the following steps to set it up:

1.	Go back to the “Administration” page and click on “DataSHIELD” section,
2.	Click “Add Permission” in the “Permissions” section, and select "Add user permission"/“Add group permission”, depending on your setup earlier. 
3.	Type the name of the user/group you defined, 
4.	Leave the default selection of “Use DataSHIELD service” and save.

<img width="504" height="358" alt="16" src="https://github.com/user-attachments/assets/06f250ee-be77-41b2-8225-dc694b9900b0" />

In case the “Add group permission” was selected earlier, now all the members of the group are allowed to execute the provided methods. The access can be revoked at any time.

### Setting Data Permissions
To make data visible for analyses, access privileges for the table have to be configured:

1.	Go to the project page, “Tables” section, 
2.	Go to the tables page by clicking on the table, 
3.	On the “Permissions” tab, click “Add” and select "Add user permission"/“Add group permission”,
4.	Enter the name of the user/group,
5.	Leave the default permission of “View dictionary and summaries”, and submit.

<img width="503" height="512" alt="17" src="https://github.com/user-attachments/assets/df599bbf-dddf-419b-9152-9d5b8b144a68" />

After saving the settings, all the group users get the ability to run DataSHIELD Methods on the table data.

Thank you very much for installing Opal/DataSHIELD. Please, inform the analyst when the data upload is finished and let them know of the password in a secure manner.

[^1]: https://www.obiba.org/pages/products/opal/
[^2]: https://opaldoc.obiba.org/en/latest/
[^3]: https://opaldoc.obiba.org/en/latest/web-user-guide/administration/databases.html#databases
[^4]: https://rockdoc.obiba.org/en/latest/ 
[^5]: https://opaldoc.obiba.org/en/latest/admin/configuration.html#reverse-proxy-configuration
[^6]: https://docs.docker.com/engine/security/security/
[^7]: https://www.docker.com/products/docker-desktop

