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

##Description

[`endpoints`](https://github.com/cornell-dti/DesignAtCornell/tree/master/server/endpoints) stores all API endpoints to perform CRUD operations for/with any displayable data on the D@C website.