## Career Profile API

To get a user's career profile:

```ruby
BnetApi::D3.career_profile('BATTLETAG')
```

## Hero Profile API

To get a user's hero's profile:

```ruby
BnetApi::D3.hero_profile('BATTLETAG', HERO_ID)
```

## Item Data API

To get an item's data:

```ruby
BnetApi::D3.item_data('ITEM_DATA')
```

## Follower Data API

To get a follower's data:

```ruby
BnetApi::D3.follower_data('FOLLOWER')
```

Available followers:

* templar
* enchantress
* scoundrel

## Artisan Data API

To get an artisan's data:

```ruby
BnetApi::D3.artisan_data('ARTISAN')
```

Available artisans:

* blacksmith
* jeweler
* scoundrel