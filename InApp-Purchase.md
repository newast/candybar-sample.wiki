## Create InApp Product for Donation and Premium Request
* After finished setup CandyBar, upload and publish apk to Google Play as **Beta Version**. After that you will be able to access InApp Products.
* Get your license key. Open **Services & APIs** in Developer Console, copy it to `License.java`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5aS0tWjVoRkR0LVU" width="700" align="middle"/></p>

* Open In-app Products, Add new product. Choose **Managed Product**, type your product id. Product id must be unique. After that, choose Continue.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5Uk1oMGp0NExGV3c" width="400" align="middle"/></p>

* Set product name, description, and price. After finished don't forget to save and set In-app product to **Active**.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5TGZwaE4yajRWTU0" width="400" align="middle"/></p>

* Use the same method to create another In-app products. Copy all of your In-app product id to `License.java`.
* Once everything is done, you can enable Donation and Premium Request in `dashboard_configurations.xml`.
