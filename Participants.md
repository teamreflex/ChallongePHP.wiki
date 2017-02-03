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