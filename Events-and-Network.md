⚠️ Check [Video tutorial](https://www.youtube.com/watch?v=Vg1HTqzO22s)

## Events Notes

![](https://github.com/KageDesu/TestRepo/blob/master/2018-10-20_15-55-36.png)

* `LOCAL` - Set only local movement mode to this Event  
>By default all events movements synchronize between all players

* `NET` - Make this event `Global`

>By default all events running for each player separately
>`Global` event runs in same time for all players

## Events plugins commands

`NET lock` - block this event. Until the event is started by one player, the others can't start it.  
`NET only [N]` - next event command will be run only for player `N`, where N - player number in party  
> Host (who started server) always player 1  

**Examples**  
> `NET only` - only for game server  
> `NET only 2` - only for player 2  
> `NET only 2|3` - only for player 2 or 3  
> `NET only 2 A` - only for player with actor 2 (actor ID)  
> `NET only 3|4 A` - only for player with actor 2 or 3  

`NET except [N]` - same that `NET only` but contrariwise

⚠️ Page is under construction...

