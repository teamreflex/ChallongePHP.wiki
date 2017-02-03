### Update Participant

```php
$params = [
  'participant[name]' => "Updated Player 1",
];
$participant->update($params);
```

Updates the participant attributes.

### Delete Participant

```php
$participant->delete();
```

Deletes the participant.

### Get Participants

```php
$challonge->getParticipants('teamreflex-bracket1');
```

Returns `Reflex\Challonge\Models\Participant` instances per participant.

### Randomize Participants

```php
$challonge->randomizeParticipants('teamreflex-bracket1');
```

Returns `Reflex\Challonge\Models\Participant` instances per participant.

### Get Participant

```php
$challonge->getParticipants('teamreflex-bracket1', 'participantId');
```

Returns a `Reflex\Challonge\Models\Participant` instance of the given participant in a tournament.