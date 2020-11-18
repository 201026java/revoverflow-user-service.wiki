# Tests

## AllTests
The test Suite is run from here

Tests are kept in 4 separate test classes:

### UserApplicationTest
Kept blank, but exists if any tests are needed for the class UserApplication

### UserControllerTest
- #### will_return_user_with_a_status_of_200
tests for a positive test case, where data given and data
received should be accurate

- #### will__not_return_user_with_a_status_of_200
tests for a successful endpoint hit, but requested endpoint
data will not exist in the database.  

- #### will_return_nothing_with_a_status_of_400
tests for a non-existent endpoint

- #### will_return_nothing_with_a_status_of_404
tests for a non-existent endpoint after being given mapping data


### UserServiceTest
Kept blank, but exists if any tests are needed for the class UserService

### RSSServiceTest
- #### test_granted_authorities_for_admin_will_return_adminAndUserRoles
tests authority to see if it returns proper data for both admin and user

- #### test_granted_authorities_user_will_return_just_userRole
tests authority to see if it can only return user authority

