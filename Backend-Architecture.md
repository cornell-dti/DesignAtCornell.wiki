# Backend Architecture Overview
```
src
     |
      --- endpoints
     |      |
     |       --- clubs
     |      |
     |       --- courses
     |      |
     |       --- events
     |      |
     |       --- majors/minors
     |
     |
      --- scripts
     |      |
     |       --- clubs_script.ts
     |      |
     |       --- courses_script.ts
     |      |
     |       --- events_script.ts
     |      |
     |       --- import_roster.ts
     |      |
     |       --- majors_minors_script.ts
     |
     |
      --- website_data_csv
     |      |
     |       --- clubs.csv
     |      |
     |       --- courses.csv
     |      |
     |       --- majors.csv
     |
     |
      --- server.ts
```

## Description

[`endpoints`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/endpoints) stores the functions to perform CRUD operations for/with courses, majors and minors, events, and clubs. Each folder contains a file that contains functions to interact with the database for the respective data types.

[`scripts`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/scripts) stores scripts for dynamic data query and database population operations for courses, majors and minors, events, and clubs. The commands to run each script can be found in [`package.json`](https://github.com/cornell-dti/DesignAtCornell/blob/master/server/package.json). It will follow the format `yarn <script-name>`

[`website_data_csv`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/website_data_csv) stores csv files with static data for courses, majors and minors, and clubs. The data in the courses_csv file is depecrated and only exists to serve as a list of design-related courses.

[`server.ts`](https://github.com/cornell-dti/DesignAtCornell/blob/master/server/server.ts) runs the server on which the API endpoints are hosted on. Each endpoint calls its respective function that is imported from the [`endpoints`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/endpoints) directory. The command to run the server is `yarn start`.

## Quality of Life

To stay in line with DTI code quality expectations, there are a few commands that can be run to automatically format and fix linting errors in the code. To do this, navigate to the [`Design@Cornell`](https://github.com/cornell-dti/DesignAtCornell) directory and run the following two commands:

* `yarn format server`
* `yarn lint:fix server`

These commands exist in the [`package.json`](https://github.com/cornell-dti/DesignAtCornell/blob/master/package.json) file at the root directory, and the [`server`](https://github.com/cornell-dti/DesignAtCornell/blob/master/server/server.ts) directory is passed as a target to these code quality scripts.