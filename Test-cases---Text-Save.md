## Test case 1.1, Show posts.
### Input:
* Navigate to site.
* Register new user.
* Login
### Output:
* A "Add New Post" button.
  
## Test case 1.2, Add post.
### Input:
* Test case 1.1
* Press "Add New Post" button.
### Output:
* A Textarea with date/time above.
* Two buttons below Save/Delete.
  
## Test case 1.3, Remove post.
### Input:
* Test case 1.2
* Press "Delete" button.
### Output:
* A message with "Deleted post."
* The post is gone.
  
## Test case 1.4, Update post.
### Input:
* Test case 1.2
* Enter some text in textarea
* Press "Save" button.
### Output:
* A message with "Saved your data."
* The date and time is updated.
* The updated text is in textarea.
  
## Test case 1.5, XSS protection.
### Input:
* Test case 1.2
* Enter `</textarea><script>alert('0wned!')` in Textarea
* Press "Save" button.
### Output:
* A message with "Saved your data."
* The updated text is in textarea.
* No popup window with text `0wned!`
  
## Test case 1.6, Manipulating posts.
### Input:
* Test case 1.1
* Copy `PHPSESSID` from browser.
* User `curl` to send wonky data trying to delete/edit other posts.
### Output:
* A message presented with text `Nice try hacker!`
