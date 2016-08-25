

## ActionCable
- Can be configured to:
  + run on a stand-alone server, or 
  + run on its own processes within the main application server.
- Uses the Rack socket hijacking API to take over control of connections from the application server.
- Manages connections internally in a multithreaded manner.
- Uses Redis as a data store for transient data, syncing content across instances of your application.

### Channels
- Mounted on a sub-URI of your main application.
- Stream from certain areas of your application and broadcast to other areas.

### Server-side
- Broadcasts certain content (think new messages or notifications) over the channel, to a subscriber. 

### Client-side
- The subscriber is instantiated with a JavaScript(jQuery) function that appends new content to the DOM.

---

## Resources
 - [How to Deploy ActionCable and Rails 5 To Production](https://gorails.com/episodes/deploy-actioncable-and-rails-5) by GoRails
  + [demo app](http://actioncable-gorails.herokuapp.com/)

```
# DHH

User                 Message                 Comment
  name:string  --->    title:string    --->    content:string
        |              content:string             ^
        |                                         |
        +-----------------------------------------+
```

- [Real-Time Rails: Implementing WebSockets in Rails 5 with Action Cable](https://blog.heroku.com/real_time_rails_implementing_websockets_in_rails_5_with_action_cable) by Heroku
  + [demo app](https://github.com/SophieDeBenedetto/action-cable-example)

```
# Heroku

Chatroom                               Comment
  slug:string    -------------------->   content:string
  topic:string                                 |
        |            Message                   |
        +---------->   content:string <--------+
```

![](https://heroku-blog-files.s3.amazonaws.com/1462551364-http-protocol.png)
![](https://heroku-blog-files.s3.amazonaws.com/1462551384-websocket-protocol.png)
![](https://heroku-blog-files.s3.amazonaws.com/1462551406-rails-rack.png)