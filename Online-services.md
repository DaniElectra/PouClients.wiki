The Pou game server has various endpoints to perform social actions.

Below is the list of currently documented endpoints:

### [`http://app.pou.me/ajax/site` endpoint](Site-endpoint)

- POST site/check_email
- POST site/reset_password
- GET site/top_likes
- POST site/register
- GET site/top_scores
- POST site/login

### [`http://app.pou.me/ajax/account` endpoint](Account-endpoint)

- POST account/save
- POST account/logout
- POST account/delete
- GET account/info
- POST account/change_nickname
- POST account/change_email
- POST account/check_password
- POST account/change_password
- POST account/scores

### [`http://app.pou.me/ajax/user` endpoint](User-endpoint)

- POST user/send_message
- GET user/favorites
- GET user/visitors
- GET user/likers
- POST user/visit
- POST user/like
- POST user/unlike
- GET user/game_sessions
- POST user/play
- GET user/messages

### [`http://app.pou.me/ajax/search` endpoint](Search-endpoint)

- POST search/visit_user_by_nickname
- POST search/visit_user_by_email
- POST search/visit_random_user
- GET search/friend_by_nickname
- GET search/friend_by_email
- GET search/random_friend

### [`http://app.pou.me/ajax/game` endpoint](Game-endpoint)

- GET game/session/info
- POST game/session/edit

### [`http://app.pou.me/ajax/notification` endpoint](Notification-endpoint)

- POST notification/claim

### [`http://app.pou.me/ajax/store` endpoint](Store-endpoint)

- POST store/thumb