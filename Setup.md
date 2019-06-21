> Increase the zoom level of the browser to see images clearly.

### 1. Create new user in Magento Admin to receive store data in API

1. *goto* System > User Roles

   ![Step 1](./images/user/1.png)

2. Click on `Add New Role` button

   ![Step 2](./images/user/2.png)

3. Enter role name (Ex. Mobile) in 'Role Info' tab

   ![Step 3](./images/user/3.png)

4. Select Resource Access to 'All' under 'Role Resource' tab

   ![Step 4](./images/user/4.png)

5. Save Role

   ![Step 5](./images/user/5.png)

6. *goto* System > All users

   ![Step 6](./images/user/6.png)

7. Click on `Add New User` button

   ![Step 7](./images/user/7.png)

8. Enter username, password and other details in 'User Info' tab

   ![Step 8](./images/user/8.png)

9. Select newly created user role(Ex. mobile) in 'User Role' tab

   ![Step 9](./images/user/9.png)

10. Save User

   ![Step 10](./images/user/10.png)

<hr/>

### 2. Setup new CMS block in Magento Admin which will be used in MageCart HomePage

1. *goto* Content > Blocks

   ![Step 1](./images/cms_block/1.png)

2. Click on `Add New Block` button

   ![Step 2](./images/cms_block/2.png)

3. Put your config inside `Content` section ([config sample](https://github.com/alexakasanjeev/magento_react_native/blob/develop/src/config/cms_block_config.json))

   ![Step 3](./images/cms_block/3.png)

> Note: The images `wysiwyg/home/banner1.jpg`, `wysiwyg/home/banner2.jpg`, `wysiwyg/home/banner3.jpg` were upload in magento manually before this step
> and category id `30` and `31` are actual category id
4. save your block 

   ![Step 4](./images/cms_block/4.png)

5. Remember the id of this newly created CMS block

   ![Step 5](./images/cms_block/5.png)

<hr/>

### 3. Installing

1. Get the code

    ```bash
    git clone https://github.com/alexakasanjeev/magento_react_native.git && cd magento_react_native
    ```

2. Install dependencies

    ```bash
    npm install
    ```

3. Change Magento base url to your magento website url in `src/config/magento.js`

   ![Step 3](./images/installation/3.png)

4. Replace username and password in `magento.js` with above created username and password

   ![Step 4](./images/installation/4.png)

5. Replace cms `home_cms_block_id` parameter in `magento.js` with the cms id you created

   ![Step 5](./images/installation/5.png)

5. Run the project

    ```bash
    # for iOS
    react-native run-ios
    ```

    ```bash
    # for android
    react-native run-android
    ```