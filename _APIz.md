# API 

## Listing
1. [Parameters](#parameters)
2. [Boards methods](#boards)

## Parameters  <a name="parameters"></a>
id - number of thread/post in existing board/thread  
board_name - name of the board, fore example `test`  

## Boards  <a name="boards"></a>

### Add board:  
POST /boards/  
Description:  
  Adds new board  
  
Resource information:  
  Requires authentication: yes  
  
Parameters:  
  >
  [string] required `name` — name of new board  
  [string] optional `description` — description of a new board  
  [int] default: 100 `max_board_pages` — Max number of pages that board can contain 
  [int] default: 5 `max_threads_on_page` — Max number of threads that board page can contain  
  [int] default: 131927361 `max_file_size` — Max file size in kilobytes  
  [int] default: 131234125 `min_file_size` — Min file size in kilobytes  
  [string] default: 5000x5000 `max_image_resolution` — Max image resolution in format {width}x{height}  
  [string] default: 5000x5000 `min_image_resolution` — Min image resolution in format {width}x{height}  
  [int] default: 300 `max_message_length` — Max count of chars for message  
  [string] default: 500 `thread_max_posts` — Max count of posts that thread on that board can contain
  

### Get board:  
GET /boards/{board_name}  

### Edit board:
PUT /boards/{board_name}

### Delete board: 
DELETE /boards/{board_name}

---

## Threads  

### Add thread:  
POST /boards/{board_name}/threads  
  
### Get thread:  
GET /boards/{board_name}/threads/{thread_id}  

### Edit thread:  
PUT /boards/{board_name}/threads/{thread_id}  
  
### Delete thread:
DELETE /boards/{board_name}/threads/{thread_id}