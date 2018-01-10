## Requirements
* Latest version of Android Studio
* Android-SDK Build tools 27
* API 26 SDK Platform
* Latest version of Android Support Library
* Java SE Development Kit 8

Take a look on this [screenshot](https://raw.githubusercontent.com/danimahardhika/candybar-library/698d102f504f5a843af4f5bc67a340a09b3c5889/screenshots/requirements.jpg) for requirements

## 1. Download Sample Project
First you need to download sample project from <a href="https://github.com/danimahardhika/candybar-sample" target="_blank">here</a>.

## 2. Import Project to Android Studio
Copy `candybar-sample-master.zip` to your Android Studio Project folder, then extract it. After that you will see `candybar-sample-master` folder, rename it to your icon pack project name. You may want to delete `candybar-sample-master.zip`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5d3YwTmZfWVE0bDg" width="600" align="middle"/>

Open Android Studio, choose **File - New - Import project** or **Import project (Eclipse ADT, Gradle, etc.)**. Choose your project folder, from example on image above my project name is `MyIconPack`.

## 3. Rename Project Package Name
Take a look at Project Navigation on left side of Android Studio, expand **app** -> expand **java** -> expand `com.material.dashboard.candybar.sample`.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5aHZ6S3kzSGZ5bm8" width="380" align="middle"/>

On top side of Project Navigation, choose **Show Options Menu**, uncheck **Compact Empty Middle Packages**.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5cFE0bDh4bW5Kd0k" width="380" align="middle"/>

For example I want to change package name to `com.daeva112.iconpack.kendra.free`. Right click on `com` -> new -> package -> type `daeva112`. Right click on `daeva112` -> new -> package -> type `iconpack`. Right click on `iconpack` -> new -> package -> type `kendra`. Right click on `kendra` -> new -> package -> type `free`. Now it should looks like image below.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5MUhYb3g1NzAtc2s" width="380" align="middle"/>

Select `activities`, `applications`, `licenses`, and `services` package (ctrl + left click). Drag to `free` package, choose **Refactor**. Now it should looks like image below.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5eWFtZGFTM1NGVmM" width="380" align="middle"/>

Check **Compact Empty Middle Packages** and delete `com.material.dashboard.candybar.sample` package.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5Um01WFVtRHlUUXM" width="380" align="middle"/>

#### Open `AndroidManifest.xml`
Change `package="com.material.dashboard.candybar.sample"` to your package name, for example `package="com.daeva112.iconpack.kendra.free"`. Still inside `AndroidManifest.xml`, scroll to bottom, take a look on image below, make sure B is same to A.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5NHh2a0VoRDZWXzA" width="600" align="middle"/>

#### Open module:app `build.gradle`
Change `applicationId "com.material.dashboard.candybar.sample"` to your package name, for example `applicationId "com.daeva112.iconpack.kendra.free"`. Open **Edit** -> **Find** -> **Replace in Path**. Text to find `import com.material.dashboard.candybar.sample.R;`. Replace with `import com.your.package.name.R;`, example `import com.daeva112.iconpack.kendra.free.R;`. Click **Find** then choose **All Files**.

<p align="center"><img src="https://drive.google.com/uc?id=0B0f4ypHfNKm5d1pfOG00Wk1VZVE" width="380" align="middle"/>

**Sync Project with Gradle Files**
<p><b>DONE</b>, you are ready to use CandyBar in your Icon Pack</p>


