# Welcome to the Bassa-mobile Developer Guide
## Configuring the Bassa-backend
Bassa-mobile directly depends on the Bassa-backend and you can't go beyond the Sign-In screen, if you haven't configured it properly. 

Go through the following steps to configure it.
- Navigate to the `./app/constants folder` from the `root` folder and open the [API.js](https://github.com/scorelab/Bassa-mobile/blob/master/app/constants/API.js) file.
- Replace the values of the following properties according to the configurations of your Bassa-backend.

```
const APIConstants = {`
  `HOST_URL: 'http://10.0.3.2',`
  `HOST_PORT: 5000,`
  `KEY: '123456789',`
`};
```

** HOST_URL property can contain one of the following 3 values, depending on your device.**
 ### Genymotion
 10.0.3.2

 ### Android Studio Emulator
 10.0.2.2

 ### External device
 obtain the IP of your computer using the `ifconfig` command on Unix-like OS or `ipconfig` command on Windows. (Computer and the device should be on the same network)

## Directory structure
- `./app/actions/` - Redux actions that change the Redux store
- `./app/components/` - Components that does't get connected with the Redux store (i.e. ActivityLoader component).
- `./app/constants/` - Reusable constants related to the project (i.e. Redux action types, API constants).
- `./app/containers/` - Containers/Components that gets connected with the Redux store (i.e. QuotaUsage component).
- `./app/CustomDrawer.js` - Drawer component used in the app.
- `./app/helpers/` - Helper functions related to the project such as API request interceptors and common utility funtions
- `./app/images/` - Static image files related to the project (i.e. App logo).
- `./app/reducers/` - Redux reducers that handle state changes
- `./app/RootNavigator.js` - Navigation routes used in the app.
- `./app/sagas/` - Redux sagas that perform async actions in the app (i.e. Setting the auth token to the API).
- `./app/services/` - API calls that return Promises (i.e. signIn).
- `./app/store/` - Redux store configurations.
- `./app/styles/` - Common styles used in the app (i.e. Status bar color).