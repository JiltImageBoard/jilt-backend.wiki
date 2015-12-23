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

#### Chats
* [GET /boards/{board_name}/threads/{thread_id}/pages/{page_num}](API_get_chat_page)  
* [POST /boards/{board_name}/threads/{thread_id}/pages/{page_num}](API_post_to_chat_page)

## Posts
* [POST /boards/{board_name}/threads/{thread_id}/posts](API_add_post)
* [GET /boards/{board_name}/threads/{thread_id}/posts/{post_num}](API_get_post)
* [PUT /boards/{board_name}/threads/{thread_id}/posts/{post_num}](API_edit_post)
* [DELETE /boards/{board_name}/threads/{thread_id}/posts/{post_num}](API_delete_post)




## Control panel
* [GET /control-panel/users/{id}/board-rights](API_cp_users_get_board_rights)

#### Authentication
* [POST /control-panel/login](API_cp_login)
* [POST /control-panel/logout](API_cp_logout)
* [POST /control-panel/resetpassword](API_cp_resetpass)


#### Users
* [POST /control-panel/users](API_cp_post_user)
* [GET /control-panel/users/{id}](API_cp_get_user)
* [GET /control-panel/users](API_cp_get_users)
* [PUT /control-panel/users/{id}](API_cp_edit_user)
* [DELETE /control-panel/users/{id}](API_cp_delete_user)
* [GET /control-panel/users/{id}/cp-rights](API_cp_get_user_cp_rights) //получает права пользователя для CP
* [PUT /control-panel/users/{id}/cp-rights](API_cp_edit_user_cp_rights) //изменяет права пользователя для CP


#### Board and chat rights
* [GET /control-panel/users/{id}/rights](API_cp_get_user_rights) //получает массив прав пользователя на борду
* [PUT /control-panel/users/{id}/rights](APt_cp_edit_user_rights)

#### Boards settings
* [GET /control-panel/boards/{id}/settings](API_cp_get_board_settings)
* [PUT /control-panel /boards/{id}/settings](API_cp_put_board_settings)

#### Bans
* [POST /control-panel/bans](API_cp_post_bans)
* [GET /control-panel/bans](API_cp_get_bans)
* [PUT /control-panel/bans](API_cp_put_bans)
* [DELETE /control-panel/bans](API_cp_delete_bans)