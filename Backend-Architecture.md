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

[`endpoints`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/endpoints) stores all API endpoints to perform CRUD operations for/with courses, majors and minors, events, and clubs.

[`scripts`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/scripts) stores scripts for dynamic data query and database population operations for courses, majors and minors, events, and clubs.

[`website_data_csv`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/website_data_csv) stores csv files with static data for courses, majors and minors, and clubs. The data in the courses_csv file is depecrated and only exists to serve as a list of design-related courses.

[`server.ts`](https://github.com/cornell-dti/DesignAtCornell/blob/master/server/server.ts) runs the server on which the API endpoints are hosted on.