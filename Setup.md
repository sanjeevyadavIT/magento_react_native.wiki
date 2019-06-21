### 1. Create new user in Magento Admin to receive store data in API

1. *goto* System > User Roles

   ![Step 1](./images/user/1.png)

2. Click on `Add New Role` button

3. Enter role name (Ex. Mobile) in 'Role Info' tab

4. Select Resource Access to 'All' under 'Role Resource' tab

5. Save Role

6. *goto* System > All users

7. Click on `Add New User` button

8. Enter username, password and other details in 'User Info' tab

9. Select newly created user role(Ex. mobile) in 'User Role' tab

10. Save User

### 2. Setup new CMS block in Magento Admin which will be used in MageCart HomePage

1. *goto* Content > Blocks

2. Click on `Add New Block` button

3. Put your config inside `Content` section ([config sample](src/config/cms_block_config.json))

> Note: The images `wysiwyg/home/banner1.jpg`, `wysiwyg/home/banner2.jpg`, `wysiwyg/home/banner3.jpg` were upload in magento manually before this step
> and category id `30` and `31` are actual category id
4. save your block 

5. Remember the id of this newly created CMS block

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

4. Replace username and password in `magento.js` with above created username and password

5. Replace cms `home_cms_block_id` parameter in `magento.js` with the cms id you created

5. Run the project

    ```bash
    # for iOS
    react-native run-ios
    ```

    ```bash
    # for android
    react-native run-android
    ```