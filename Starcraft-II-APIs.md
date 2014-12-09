## Profile API

### Profile

To get the profile data for a user:

```ruby
BnetApi::SC2.profile(PROFILE_ID, REGION, 'PROFILE_NAME')
```

### Ladders

To get the ladders for a profile:

```ruby
BnetApi::SC2.profile_ladders(PROFILE_ID, REGION, 'PROFILE_NAME')
```

### Match History

To get the match history for a profile:

```ruby
BnetApi::SC2.match_history(PROFILE_ID, REGION, 'PROFILE_NAME')
```

## Ladder API

To get the data for a ladder:

```ruby
BnetApi::SC2.ladder(LADDER_ID)
```

## Data APIs

### Achievements

To get achievements data:

```ruby
BnetApi::SC2.achievements_data
```

### Rewards

To get rewards data:

```ruby
BnetApi::SC2.rewards_data
```