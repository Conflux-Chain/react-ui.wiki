### Run jest test
   ```
   yarn run jest -c .jest.config.js -u --expand --watchAll --no-cache --coverage
   ```

## Install the [live-server](https://www.npmjs.com/package/live-server)
   ```
   npm install -g live-server
   ```

## View the report 
```
live-server coverage/lcov-report
```

 Then you can open the link `http://127.0.0.1:8080` to view the report in real-time

   If you want to see the coverage for a single test you just use 'p' to match the pattern of the file name. [Guide](https://github.com/facebook/jest/issues/7331#issuecomment-511121019)