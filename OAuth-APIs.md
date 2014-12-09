This library isn't concerned with the OAuth authentication, just retrieving data from the API.

You can use the [OmniAuth Bnet](https://github.com/Blizzard/omniauth-bnet) or any other OAuth library to authenticate against the Battle.net OAuth service, and then just pass the user's OAuth Access Token to the OAuth API methods.

## Account ID

To get the user's account ID:

```ruby
BnetApi::OAuth.account_id('ACCESS_TOKEN')
```

## Battletag

To get the user's battletag:

```ruby
BnetApi::OAuth.battletag('ACCESS_TOKEN')
```

## Starcraft II Profile

To get the user's Starcraft II profile:

```ruby
BnetApi::OAuth.sc2_profile('ACCESS_TOKEN')
```

## World of Warcraft Profile

To get the user's World of Warcraft profile:

```ruby
BnetApi::OAuth.wow_profile('ACCESS_TOKEN')
```