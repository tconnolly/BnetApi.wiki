## Achievement API

To get the data for an achievement:

```ruby
BnetApi::WoW.achievement(2144)
```

## Auction Data API

The Auction Data API returns the URL of a JSON file containing an auction data dump generated at the time of the `lastModified` return value.

### Sample Request

```ruby
BnetApi::WoW.auction_data('REALM')
```

### Sample Response

```ruby
{ 
  "files" => [{
    "url" => "http://eu.battle.net/auction-data/7181c5e54bd6d781d46bdadec17e3637/auctions.json",
    "lastModified" => 1418050857000
  }]
}
```

## Battlepet API

### Battlepet Abilities

To get a battlepet ability from the API:

```ruby
BnetApi::WoW.battlepet_ability(640)
```

### Battlepet Species

To get a battlepet species from the API:

```ruby
BnetApi::WoW.battlepet_species(258)
```

### Battlepet Stats

To get the default stats for a battlepet:

```ruby
  BnetApi::WoW.battlepet_stats(258)
```

The Battlepet Stats API also has three optional parameters:

* level
* breedId
* qualityId

Any or all of these can be passed in as named parameters after the species ID:

```ruby
BnetApi::WoW.battlepet_stats(258, level: 25, breedId: 5, qualityId: 4)
```

## Challenge Mode API

### Realm

To get the challenge mode leaderboard for a realm:

```ruby
BnetApi::WoW.challenge_mode_realm('REALM')
```

### Region

To get the challenge mode leaderboard for the region:

```ruby
BnetApi::WoW.challenge_mode_region
```

## Character Profile API

To get the basic data for a character:

```ruby
BnetApi::WoW.character('Thunderhorn', 'Ragwolf')
```

Example response:

```ruby
{
  "lastModified"=>1418164654000,
  "name"=>"Ragwolf",
  "realm"=>"Thunderhorn",
  "battlegroup"=>"Misery",
  "class"=>8,
  "race"=>5,
  "gender"=>1,
  "level"=>100,
  "achievementPoints"=>9225,
  "thumbnail"=>"wildhammer/209/92974033-avatar.jpg",
  "calcClass"=>"e",
  "totalHonorableKills"=>26931
}
```

To get any additional data fields, pass them in as extra symbol values:

```ruby
BnetApi::WoW.character('REALM', 'CHARACTER_NAME', :achievements, :quests)
```

To get all additional data fields, pass in :all as the extra parameter:

```ruby
BnetApi::WoW.character('REALM', 'CHARACTER_NAME', :all)
```

Available optional fields:

* achievements
* appearance
* feed
* guild
* items
* mounts
* pets
* petSlots
* progression
* pvp
* quests
* reputation
* stats
* talents
* titles
* audit

## Guild API

To get the basic data for a guild:

```ruby
BnetApi::WoW.guild('Thunderhorn', 'Banana Revolution')
```

Example response:

```ruby
{
  "lastModified"=>1418205956000,
  "name"=>"Banana Revolution",
  "realm"=>"Thunderhorn",
  "battlegroup"=>"Misery",
  "level"=>25,
  "side"=>1,
  "achievementPoints"=>1965,
  "emblem"=>
    {
      "icon"=>78,
      "iconColor"=>"ff101517",
      "border"=>3,
      "borderColor"=>"ff0f1415",
      "backgroundColor"=>"fffffc14"
    }
}
```

To get any additional data fields, pass them in as extra symbol values:

```ruby
BnetApi::WoW.guild('REALM', 'GUILD_NAME', :news, :achievements)
```

To get all additional data fields, pass in :all as the extra parameter:

```ruby
BnetApi::WoW.guild('REALM', 'GUILD_NAME', :all)
```

Available optional fields:

* members
* achievements
* news
* challenge

## Item API

To get the data for an item:

```ruby
BnetApi::WoW.item(18803)
```

Example response:

```ruby
{
  "id"=>18803,
  "disenchantingSkillRank"=>225,
  "description"=>"Property of Finkle Einhorn, Grandmaster Adventurer",
  "name"=>"Finkle's Lava Dredger",
  "icon"=>"inv_gizmo_02",
  "stackable"=>1,
  "itemBind"=>1,
  "bonusStats"=>[
    {"stat"=>51, "amount"=>11},
    {"stat"=>5, "amount"=>18},
    {"stat"=>6, "amount"=>16},
    {"stat"=>7, "amount"=>19}
  ],
  "itemSpells"=>[],
  "buyPrice"=>474384,
  "itemClass"=>2,
  "itemSubClass"=>5,
  "containerSlots"=>0,
  "weaponInfo"=>
    {
      "damage"=>
        {
          "min"=>81, 
          "max"=>122, 
          "exactMin"=>81.0, 
          "exactMax"=>122.0
        }
      "weaponSpeed"=>2.9,
      "dps"=>35.0
    },
  "inventoryType"=>17,
  "equippable"=>true,
  "itemLevel"=>70,
  "maxCount"=>0,
  "maxDurability"=>120,
  "minFactionId"=>0,
  "minReputation"=>0,
  "quality"=>4,
  "sellPrice"=>94876,
  "requiredSkill"=>0,
  "requiredLevel"=>60,
  "requiredSkillRank"=>0,
  "itemSource"=>{"sourceId"=>179703, "sourceType"=>"GAME_OBJECT_DROP"},
  "baseArmor"=>0,
  "hasSockets"=>false,
  "isAuctionable"=>false,
  "armor"=>0,
  "displayInfoId"=>31265,
  "nameDescription"=>"",
  "nameDescriptionColor"=>"000000",
  "upgradable"=>true,
  "heroicTooltip"=>false,
  "context"=>"",
  "bonusLists"=>[],
  "availableContexts"=>[""],
  "bonusSummary"=>
  {
    "defaultBonusLists"=>[], 
    "chanceBonusLists"=>[], 
    "bonusChances"=>[]
  }
}
```

To get the data for an item set:

```ruby
BnetApi::WoW.item_set(1060)
```

## PvP API

To get the PvP leaderboard for a bracket:

```ruby
BnetApi::WoW.pvp('2v2')
```

Available brackets:

* 2v2
* 3v3
* 5v5
* rbg

## Quest API

To get the data for a quest:

```ruby
BnetApi::WoW.quest(13146)
```

Example response:

```ruby
{
  "id"=>13146,
  "title"=>"Generosity Abounds",
  "reqLevel"=>77,
  "suggestedPartyMembers"=>0,
  "category"=>"Icecrown",
  "level"=>80
}
```
## Realm Status API

To get the status of all realms in the region:

```ruby
BnetApi::WoW.realm_status
```

## Recipe API

To get the data for a recipe:

```ruby
BnetApi::WoW.recipe(33994)
```

## Spell API

To get the data for a spell:

```ruby
BnetApi::WoW.spell(8056)
```