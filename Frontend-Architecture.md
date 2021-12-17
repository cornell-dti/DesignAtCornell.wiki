# Frontend Architecture Overview
```
src
     |
      --- 404
     |      |
     |       --- PageNotFound
     |
      --- areas-of-study
     |      |
     |       --- dashboard
     |            |
     |             --- ApplyTags
     |            |
     |             --- AreaOfStudyModal
     |            |
     |             --- Dashboard
     |            |
     |             --- StudiesGrid
     |      |
     |       --- title
     |            |
     |             --- Title
     |      |
     |       --- AreasOfStudy
     |
     |
      --- clubs
     |      |
     |       --- dashboard
     |            |
     |             --- ClubBubble
     |            |
     |             --- Dashboard
     |            |
     |             --- Sort
     |      |
     |       --- title
     |            |
     |             --- FilterBar
     |            |
     |             --- FilterDropdown
     |            |
     |             --- Title
     |      |
     |       --- Clubs
     |
      --- components
     |      |
     |       --- ButtonStyles
     |      |
     |       --- ContainerStyles
     |      |
     |       --- DashboardElementStyles
     |      |
     |       --- DashboardGridStyles
     |      |
     |       --- FilterBarStyles
     |      |
     |       --- FormStyles
     |      |
     |       --- ModalStyles
     |      |
     |       --- TitleStyles
     |
      --- constants
     |      |
     |       --- images
     |
      --- events
     |      |
     |       --- colors
     |      |
     |       --- departments
     |      |
     |       --- filter-criteria
     |
      --- explore-courses
     |      |
     |       --- courses
     |            |
     |             --- CourseBubble
     |            |
     |             --- Courses
     |            |
     |             --- Sort
     |      |
     |       --- title
     |            |
     |             --- FilterBar
     |            |
     |             --- FilterDropdown
     |            |
     |             --- Title
     |      |
     |       --- Courses
     |
      --- footer
     |      |
     |       --- Footer
     |
      --- header
     |      |
     |       --- Header
     |
      --- homepage
     |      |
     |       --- Homepage
     |
      --- pagination
     |      |
     |       --- Pagination
     |
      --- placeholder
     |      |
     |       --- Placeholder
     |
      --- static
     |      |
     |       --- images
     |

```

## Description
pages
* [`homepage`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/homepage) the landing page when visiting Design@Cornell
* [`404`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/404) the Not Found page
* [`explore-courses`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/explore-courses) displays individual cards for design courses
* [`areas-of-study`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/areas-of-study) displays design-related majors/minors
* [`clubs`](https://github.com/cornell-dti/DesignAtCornell/tree/frontend-documentation/design-at-cornell/src/clubs) displays individual cards for design-related student organizations
* [`events`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/events) displays design-related events

[`components`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/components) styling sheets of components shared across multiple pages

[`header`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/header) and [`footer`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/footer) on every page for e``asy page navigation

[`pagination`](https://github.com/cornell-dti/DesignAtCornell/tree/frontend-documentation/design-at-cornell/src/pagination) on the bottom of [`explore-courses`](https://github.com/cornell-dti/DesignAtCornell/tree/master/design-at-cornell/src/explore-courses) and [`clubs`](https://github.com/cornell-dti/DesignAtCornell/tree/frontend-documentation/design-at-cornell/src/clubs) pages