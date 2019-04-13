Mongo DB Enterprise is free for evaluation and development. This wiki article walks through setting up the Mongo Shell on Windows.  

# Install Mongo DB

* Navigate to [https://www.mongodb.com/download-center/enterprise](https://www.mongodb.com/download-center/enterprise)

* Select Windows X64

* Download the MSI

* On your computer navigate to the installation path `C:\Program Files\MongoDB\Server\4.0\bin` (may vary depending on where you chose to install and latest version installed. 

* The `bin` directory contains all the executables that are distributed.


# Set up the path

* Set up the path by typing _System Environment Variables_ in the search box

* Click on the **Advanced** tab

* Click on **Enviroment Variables...**

* System variables, select **Path** and click **Edit**. You will see a list of folders.

* Click on **New** and enter the directory path of Mongo. For example  `C:\Program Files\MongoDB\Server\4.0\bin` 

* Move the Eniroment Variable for Mongo DB to the top by selecting it and clicking on **Move Up**. This is just in case you have an older version of MongoDB installed so you don't accidently run an older version. 

* Click **OK**

# Confirm MongoDB Shell installation

* Open command prompt. Type _cmd_ in the search box. 

* Enter `mongo --nodb` in the command prompt. If MongoDB is successfully installed it will display the version. This does not connect to the MongoDB database

* To quit, enter in command prompt `quit()`

# Issues

If you have issues installing visit [Install MongoDB Enterprise](https://docs.mongodb.com/manual/administration/install-enterprise/)



