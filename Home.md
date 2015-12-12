# API 

## Listing
1. [Parameters](#parameters)

## Parameters  <a name="parameters"></a>
id - number of thread/post in existing board/thread  
board_name - name of the board, fore example `test`  

## Boards  

### Add board:  
POST /boards/  


### Get board:  
GET /boards/{board_name}  

### Edit board:
PUT /boards/{board_name}

### Delete board: 
DELETE /boards/{board_name}


## Threads  

### Add thread:  
POST /boards/{board_name}/threads  
  
### Get thread:  
GET /boards/{board_name}/threads/{thread_id}  

### Edit thread:  
PUT /boards/{board_name}/threads/{thread_id}  
  
### Delete thread:
DELETE /boards/{board_name}/threads/{thread_id}