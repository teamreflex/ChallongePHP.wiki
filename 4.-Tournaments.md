### Get Tournament

```php
$tournament = $challonge->getTournament('teamreflex-bracket1');
```

Returns `Reflex\Challonge\Models\Tournament` for the given bracket.

The bracket name syntax is: subdomain-bracketId. If you aren't using a subdomain, then you would just use bracketId.

### Get Tournaments

```php
$challonge->getTournaments();
```

As basic as it gets. Returns `Reflex\Challonge\Models\Tournament` for each bracket generated with the account attached to the current API key.

### Create Tournament

```php
$params = [
  'tournament[name]' => "My First Bracket",
  'tournament[tournament_type]' => 'single elimination',
  'tournament[subdomain]' => "teamreflex",
  'tournament[url]' => str_random(16),
  'tournament[hold_third_place_match]' => true,
  'tournament[show_rounds]' => true,
];
$tournament = $challonge->createTournament($params);
```

You can see all available params here: http://api.challonge.com/v1/documents/tournaments/create

Will return a `Reflex\Challonge\Models\Tournament` instance for the given bracket.

### Start Tournament

```php
$tournament->start();
```

Closes registration and begins the tournament. Will throw `Reflex\Challonge\Exceptions\AlreadyStartedException` if the bracket has already been started.

### End Tournament

```php
$tournament->finalize();
```

Closes the tournament. Will throw `Reflex\Challonge\Exceptions\StillRunningException` if the bracket has already been started.

### Reset Tournament

```php
$tournament->reset();
```

Resets the tournament, clearing all scores and attachments.

### Update Tournament

```php
$params = [
  'tournament[name]' => "My First Updated Bracket",
];
$tournament->update($params);
```

Updates the tournament attributes.

### Delete Tournament

```php
$tournament->delete();
```

Deletes the tournament.

### Add Participant

```php
$params = [
  'participant[name]' => "Player 1",
];
$tournament->addParticipant($params);
```

You can see all available params here: http://api.challonge.com/v1/documents/participants/create

Will return a `Reflex\Challonge\Models\Participant` instance.

### Bulk Add Participant

```php
$params = [
  [
    'participant[name]' => "Player 2",
  ],
  [
    'participant[name]' => "Player 3",
  ],
];
$tournament->bulkAddParticipant($params);
```

You can see all available params here: http://api.challonge.com/v1/documents/participants/create

Will return an array of `Reflex\Challonge\Models\Participant` instances.