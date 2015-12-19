## Response errors
* [Errors](API_errors)

## Boards
* [POST /boards/](API_add_board)
* [GET /boards/{board_name}/pages/{page_num}](API_get_board)
* [PUT /boards/{board_name}](API_edit_board)
* [DELETE /boards/{board_name}](API_delete_board)

## Threads
* [POST /boards/{board_name}/threads](API_add_thread)
* [GET /boards/{board_name}/threads/{thread_id}](API_get_thread)
* [PUT /boards/{board_name}/threads/{thread_id}](API_edit_thread)
* [DELETE /boards/{board_name}/threads/{thread_id}](API_delete_thread)

## Posts
* [POST /boards/{board_name}/threads/{thread_id}/posts](API_add_post)
* [GET /boards/{board_name}/threads/{thread_id}/posts/{post_num}](API_get_post)
* [PUT /boards/{board_name}/threads/{thread_id}/posts/{post_num}](API_edit_post)
* [DELETE /boards/{board_name}/threads/{thread_id}/posts/{post_num}](API_delete_post)


## Control panel
* [POST /control-panel/login](API_cp_login)
* [POST /control-panel/logout](API_cp_logout)
* [PUT /control-panel/account/](API_cp_account_edit)

### Users
* [POST /control-panel/users](API_post_cp_user)
* [GET /control-panel/users/{id}](API_get_cp_user)
* [GET /control-panel/users](API_get_cp_users)
* [PUT /control-panel/users/{id}](API_edit_cp_user)
* [DELETE /control-panel/users/{id}](API_delete_cp_user)  

#### Users rights
* [GET /control-panel/users/{id}/rights](API_get_cp_user_rights) 
* [PUT /control-panel/users/{id}/rights](API_edit_cp_user_rights)