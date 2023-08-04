## Methods

- [GET game/session/info](#get-gamesessioninfo)
- [POST game/session/edit](#post-gamesessionedit)

## GET game/session/info

This method returns the data of a game session.

### Parameters

| Field | Notes |
| --- | --- |
| id | Game session ID. |
| v | Game version? Always 1. |

### Response

| Type | Field | Notes |
| --- | --- | --- |
| string | s | [Game session table](Online-game-sessions#gamesessiontable) object as a string. |
| string | v | Game version? Always 1. |
| int | mI | Number of my turn. |
| string | t | Turn count (starts at 1). |
| string | tO | Number of current turn. |
| string | lT | Unix timestamp of when the last turn was played. |
| string | e | Numeric bool telling if the session has ended as a string. |
| string | c | Numeric bool telling if the session finished by giving up as a string. |
| string | wB | Number of winner player as a string. |
| string | wC | Unknown purpose. |
| bool | ok | If the request has been successful. |
| array<[Notification](Online-common-objects#notification)> | unclaimedNotifications | Optional. Unclaimed awards. |

## POST game/session/edit

This method updates a game session on the server.

### Parameters

| Field | Notes |
| --- | --- |
| id | Game session ID. |
| v | Game version? Always 1. |
| ch | [PouHash](Online-connection-(Authentication)#pouhash)(payload + game_version) |
| tO | Number of current turn. |
| e | Numeric bool telling if the session has ended. |
| c | Numeric bool telling if the session finished by giving up. |
| wB | Number of winner player. |
| wC | Unknown purpose. |

### Payload

The payload is the [game session table](Online-game-sessions#gamesessiontable) as a JSON.

### Response

| Type | Field | Notes |
| --- | --- | --- |
| bool | success | If the request has been successful. |