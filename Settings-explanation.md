# Account settings

| ![image](https://github.com/vinaghost/TravianBotSharp/assets/29301246/17fc3c9d-eaa0-4f02-9e2b-243f563a5c5e) | 
|:--:| 
| *Account settings UI* |


## Account information

### Tribe

The selected tribe will apply to **new** villages in the future. 

_This setting won't affect old villages (villages TBS found before)_

## Activity settings

### Work time

Time per access can be online, if you use multiple access TBS will rotate for you.

### Sleep time

The time account is offline and the browser will be shut down, no activity at this time.

_If you have multiple access, consider using short sleep time to simulate break time between duals_

## Delay settings

### Click delay

Delay between clicks prevents inhuman reaction 

### Task delay

Delay between tasks, this is the time delay after each task shown in debug tab

## Update settings

### Auto load village

If enabled, when new villages are founds, TBS will navigate to the field & building page to update.


# Village settings

| ![image](https://github.com/vinaghost/TravianBotSharp/assets/29301246/e49b050c-e237-4f45-b3fb-e98610c9980c) | 
|:--:| 
| *Village settings UI* |

## Upgrade settings

### Use hero resources
When upgrading, if lack of resources, TBS will go into hero's inventory to take resources.

### Use Roman queue logic
Normally TBS will build with 1 building or 2 buildings (if has plus)

When this option is enabled, it will be assumed to build like the Roman tribe, maximum 2 buildings or 3 buildings (if has plus)

### Use Watch ads upgrade method 
TBS will use the right Upgrade button to upgrade buildings

## Auto refresh

### Enable auto refresh
If enabled, TBS will update resource field page to get info about storage

### Refresh every

These settings allow you to config how long TBS should update this village

## NPC Crop exchange settings
### Enable NPC Crop exchange

If enabled, TBS will auto NPC crop into other resources

### Granary

How full is the granary to trigger auto NPC 

### Ratio

How TBS divides resources

Formula is sum_all_resource * ( ratio res / sum ratio res) = resource each res

## Village information

### Tribe
This setting is for troop training below, choose the correct tribe for the village to get training troop works

## Troop training settings

### Enable train troop

If enabled, TBS will auto train troop

### Next train troop

Train troop will loop through all buildings its need (barrack, stable, and workshop) 

After trained troop, TBS will wait until next train troop and start again

### Train maximum number if low on resource

You set troop should train 10 units but resource only allow 9 units.

If enabled, TBS will train 9 units otherwise it won't train.

### Train in barrack/stable/workshop

None means disable
Min = 1 & Max = 10 means random between 1 < x < 10