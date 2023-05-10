Currently, there are 3 primary selectors you will call methods from on Blackstone.
These selectors currently work for:
- if statements
- actions
- events

## player
This selector encompasses players. 

Example:
```
event player.join {
  player.sendMessage("Hello!");
}
```

## entity
This selector encompasses mobs and entitities.

Example:
```
event entity.entityDmg {
  plot.cancelEvent();
}
```

## plot
This selector - seen in the example above - handles game actions & if game statements.
Example:
```
event player.onJoin {
  plot.setBlock(loc(10, 100, 10), item(stone))
}
```