## Description
It performs editing post action for the user. It takes username and post id as path parameters and a json object containing post attributes that is requested to be edited. It updates the given attributes of the given post in the database. 

## URI
http://ec2-35-158-103-6.eu-central-1.compute.amazonaws.com:5000/api/editPost/<string:ownerUsername>/<int:postId>

## Parameters
### Path Parameters
These parameters are taken in the URL.
<pre><code>postId:<integer> -> id of the post that is requested to be viewed
ownerUsername:<string> -> username of the user that requested edit action
</code></pre>

### Body Parameters
These parameters are taken in json body.
<pre><code>
</code></pre>

## Responses