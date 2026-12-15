# Composing Feed Entries

## Introduction

When you are done, each new kind of feed entry reads as one plain sentence about
who did what to which record, shows every fact it records, credits whoever
actually acted, and reaches only the audiences allowed to read it.

The examples follow two fictional apps: Trowel, a contractor app (office manager
Nadia K., crew lead Marcus T., customer Lena Ortiz), and Deskhive, a coworking
app (member Ines Duarte, admin Kate M., volunteer host Sam W.).

<a id="adding-a-new-kind-of-entry"></a>

## Adding a New Kind of Entry

Follow these steps, in order, for every new verb:

| Step | Do this | Rules |
|---|---|---|
| 1. Write the sentences | For each way the event happens (a person does it, the app does it, nobody known does it), write the headline and the body's facts exactly as a reader sees them. | [Headlines](#headlines) |
| 2. Name the verb | One word, the app's real action, in base form, with no object in it: `log`, not `log_mail`. A new record is `create`, whatever it is. | [Verbs](#verbs) |
| 3. Pick the actor | The person who acted; the app's own party when the app acted; `anonymously()` when nobody is known. Pass `by()` explicitly in webhooks, jobs, commands and devices. | [Actors](#actors) |
| 4. Pick the other roles | By the sentence's preposition. | [Roles by preposition](#choosing-roles-by-preposition) |
| 5. Check every label | Each participant's `toFeed()` label is the record's name, with its type word and number, and nothing else. | [Labels](#labels) |
| 6. Write the headline | One clause, in `routes/feed.php`. Values that aren't participants enter with `bind()`. | [Headlines](#headlines) |
| 7. Show every fact | Every key in `data()` and every binding appears in the headline or a body, or is removed. | [Bodies](#bodies) |
| 8. Set the presentation | `icon()`, `intent()` and `rail()` on every verb. | [Intents and Rails](#intents-and-rails) |
| 9. Declare grouping | A `noun()` for every object type; `objects()` for one action on many records; a group headline per axis for repeated actions. | [Groups](#groups) |
| 10. Classify the audience | Name the verb in the `only()` or `except()` list, and the type in the `objectType()` list, of every restricted feed. Filter records marked private with `query()`. | [Audiences](#audiences) |
| 11. Verify | Read each case back, compare `$item->headline()->toString()` and the featured bodies with step 1 word for word, and run `php artisan storyfeed:doctor`. | |

<a id="four-common-mistakes"></a>

## Four Common Mistakes

### A Fact Recorded but Never Shown

Values in `data()` are never drawn, and every payload still carries them:

```php memo="app/Events/PaymentReceived.php" at="toFeedActivity()"
// Before: the amount and method sit unused in data(), and the
// account owner who connected the card reader is credited.
return Storyfeed::activity()
    ->by($this->payment->account->connectedBy)
    ->action('pay', $this->payment->invoice)
    ->data(['amount' => $this->payment->amount_cents, 'method' => 'card']);
```

Make the payment a record with its own body, put it in the `result` role, and
feature that role so its body is the row's body:

```php memo="app/Models/Payment.php" at="toFeed()"
use Illuminate\Support\Number;
use Storyfeed\Body\KeyValue;
use Storyfeed\FeedEntity;

return FeedEntity::make()
    ->label("Payment on Invoice {$this->invoice->number}")
    ->data('settles', $this->settles_invoice) // read by the headline
    ->body(KeyValue::make()->items([
        'Invoice' => KeyValue::verbatim("Invoice {$this->invoice->number}"),
        'Amount' => Number::currency($this->amount_cents / 100, 'CAD', 'en_CA'),
        'Method' => $this->method_label,
        'Balance' => $this->settles_invoice ? 'Paid in full' : 'Part payment',
    ]));
```

```php memo="routes/feed.php"
use App\Models\Invoice;
use Storyfeed\ActivityContext;
use Storyfeed\Facades\Story;

// One action, one verb: the payment decides the wording.
Story::for(Invoice::class)->verb('pay')
    ->headline(fn (ActivityContext $activity) => $activity->result()?->data('settles')
        ? ':actor marked :object as paid'
        : ':actor recorded a :amount payment on :object')
    ->featuringResult()->icon('circle-dollar-sign')->intent('success')->rail('actor');
```

```php memo="app/Events/PaymentReceived.php" at="toFeedActivity()"
use Illuminate\Support\Number;
use Storyfeed\Facades\Storyfeed;

$payment = $this->payment;

return Storyfeed::activity()
    ->by($payment->recordedBy ?? 'Trowel') // a person keyed it in, or the app took it
    ->action('pay', $payment->invoice)
    ->resulting($payment)
    ->bind('amount', Number::currency($payment->amount_cents / 100, 'CAD', 'en_CA'));
```

| Before | After |
|---|---|
| Kate M. recorded a payment on Invoice INV-0042 | Trowel marked Invoice INV-0042 as paid · `Invoice INV-0042 · $4,200.00 · Card · Paid in full` |

### A Label That Carries the Sentence

A label that names another participant repeats it in every headline:

```php memo="app/Models/Guest.php" at="toFeed()"
// Before: reads "Ines Duarte is expecting Tom Becker (guest of Ines Duarte)".
return FeedEntity::make()->label("{$this->name} (guest of {$this->host->name})");
```

The label is the guest's name. The host fills a role; the visit's time and
place are the body:

```php memo="app/Models/Guest.php" at="toFeed()"
use Storyfeed\Body\KeyValue;
use Storyfeed\FeedEntity;

return FeedEntity::make()
    ->label($this->name)
    ->body(KeyValue::make()->items([
        'When' => $this->expected_at->timezone($this->location->timezone)->format('D j M · g:i a'),
        'Where' => $this->location->name,
    ]));
```

```php memo="routes/feed.php"
use App\Models\Guest;
use Storyfeed\Facades\Story;

Story::for(Guest::class)->verb('expect')
    ->headline(':actor added :object as a guest[ of :target]')
    ->icon('user-plus')->intent('info')->rail('activity');
```

```php memo="app/Events/GuestExpected.php" at="toFeedActivity()"
use Storyfeed\Facades\Storyfeed;

$activity = Storyfeed::activity()->by($this->recordedBy)->action('expect', $this->guest);

// The host is the target only when someone else entered the guest.
return $this->recordedBy->is($this->guest->host) ? $activity : $activity->for($this->guest->host);
```

| Before | After |
|---|---|
| Ines Duarte is expecting Tom Becker (guest of Ines Duarte) | Ines Duarte added Tom Becker as a guest · `Tue 15 Dec · 2:00 pm · 18 Elm Row` |

### The Wrong Actor

A paired device, a connected integration or a scheduled job runs with someone's
account. Credit the person who acted, or the app:

```php memo="app/Providers/AppServiceProvider.php" at="boot()"
use Storyfeed\Facades\Storyfeed;
use Storyfeed\Models\Party;

Storyfeed::parties(['Deskhive']);
Party::make('Deskhive', data: ['$media' => ['icon' => asset('brand/mark.svg')]]);
```

```php memo="app/Http/Controllers/DeskMailController.php" at="store()"
use Storyfeed\Facades\Storyfeed;

// Before: ->by($request->user()), the admin who paired the desk.
Storyfeed::activity()
    ->by($desk->hostOnDuty)        // the person who handed it over
    ->generator($desk)             // labelled "the front desk"
    ->at($desk->location)          // the desk's own feed scopes on this
    ->action('log', $parcel)       // labelled "a parcel"
    ->for($parcel->member)
    ->publish();
```

| Before | After |
|---|---|
| Kate M. logged Parcel for Ines Duarte | Sam W. logged a parcel for Ines Duarte via the front desk |
| Scheduler sent a reminder | Deskhive reminded Ines Duarte about the pricing workshop |

### A Group That Says "Created Items"

One bulk action recorded in a loop, a type with no noun and labels that are
schedules read as "created items" over tiles that say "Every day". Record one
action on many records as one [composite](/shaping/composites). The verb stays
`create`, and the type's own headline and noun word the group:

```php memo="routes/feed.php"
use App\Models\OpeningHours;
use Storyfeed\Facades\Story;

Story::for(OpeningHours::class)->fallback()->noun('opening hours|opening hours');
Story::for(OpeningHours::class)->verb('create')
    ->headline(':actor set :object[ at :target]') // many read "set opening hours"
    ->icon('clock')->intent('info')->rail('activity');
```

```php memo="app/Http/Controllers/OpeningHoursController.php" at="store()"
use Storyfeed\Facades\Storyfeed;

// Before: one publish() per room, in a loop.
Storyfeed::activity()
    ->by($request->user())
    ->action('create')
    ->objects($rooms->map->openingHours) // each labelled "East Room opening hours"
    ->to($location)
    ->publish();
```

| Before | After |
|---|---|
| Kate M. created items | Kate M. set opening hours at 18 Elm Row (43 members) |

<a id="verbs"></a>

## Verbs

A verb is one word: the action alone, in base form. The object says what it
happened to, and the headline, declared per type and verb, says it in words.
See [Choosing a Verb](/cookbook/choosing-a-verb).

| Instead of | Record | Object |
|---|---|---|
| `log_mail`, `collect_mail` | `log`, `collect` | the parcel |
| `expect_guest`, `check_in`, `check_out` | `expect`, `arrive`, `leave` | the guest, the visit |
| `send_reminder`, `issue_invoice` | `remind`, `issue` | the event, the invoice |
| `add_comment`, `internal_note` | `create` | the comment or note |
| `pay_part` | `pay`, with a headline closure that reads the payment | the invoice |
| `change_status` | `update`, with the new stage as `result` | the job |

Who may read an activity is never part of its verb. A note marked internal is
`create` on that note, [filtered by each audience's feed](#records-private-to-one-audience).

<a id="headlines"></a>

## Headlines

| Rule | Good | Bad |
|---|---|---|
| One clause: one actor, one verb, the records it names. Amounts, dates, times, addresses, reasons and channels go in the body, except a part payment's amount. | Nadia K. delivered Estimate #1017 | Nadia K. sent Estimate #1017 for #441 Maple Street Bakery washroom totalling $4,200.00 by email |
| A posted message, note or comment is the body, never the headline. | Marcus T. added a note to #441 … | Marcus T. noted: "Old tiles are off…" |
| A creation row names a record labelled by type word and number. | Nadia K. issued Invoice INV-0042 | Nadia K. issued a new invoice |
| A creation row for a record labelled by name says what kind it is; the body introduces it. | Nadia K. created a new job | Nadia K. created #441 Maple Street Bakery washroom from Request #4532 |
| A document names only itself; its body says what it belongs to. | Estimate #1017 was accepted | Estimate #1017 for #441 Maple Street Bakery washroom was accepted |
| Sending any document to a customer is one verb, `deliver`. | Nadia K. delivered Invoice INV-0042 | Nadia K. emailed INV-0042 |
| A customer is named in a headline only when they acted, or when the action was for them and no record in the headline belongs to them. Otherwise record them as `context`. | Sam W. logged a parcel for Ines Duarte | Nadia K. delivered Invoice INV-0042 to Lena Ortiz |

Words live in the template, never in the recording code. Bind user-entered
text with [`bind()`](/basics/recording-activities#binding-literal-values).

<a id="labels"></a>

## Labels

A label is the record's name, nothing more:

| The record has | Its label | Example |
|---|---|---|
| a type and a printed number | type word, then the number as printed | `Invoice INV-0042`, `Request #4532` |
| a number and a name | both | `#441 Maple Street Bakery washroom` |
| a name | the name | `East Room` |
| neither, and exists as part of another record | its kind plus that record's label | `Payment on Invoice INV-0042` |
| neither, and its only identity is its time | its date and time | `Mon 4 Jan, 9:00 am` |
| no identity at all (a kind of thing) | an article and lower case | `a parcel` |

A label never holds another participant, a status, or a time for a record that
has an owner or a number. A database id is never a label's number. When a
label starts with a type word, return its initials from `feedMedia()`:

```php memo="app/Models/Invoice.php"
use Storyfeed\FeedContext;
use Storyfeed\FeedMedia;

public static function feedMedia(FeedContext $context): ?FeedMedia
{
    return FeedMedia::make(url: route('invoices.show', $context->key()), initials: 'I');
}
```

<a id="choosing-roles-by-preposition"></a>

## Choosing Roles by Preposition

| The sentence says | Role | Recording call |
|---|---|---|
| who did it | actor | `by()` |
| what it was done to | object | `action('verb', $record)` |
| to, for, on, with | target | `to()`, `for()`, `on()`, `with()` |
| from (where it came from) | origin | `origin()`; `from()` sets the target |
| at, in a place | location | `at()` |
| via a device or app | generator | `generator()` |
| to a new status, producing | result | `resulting()` |
| within a containing record, or the customer a row is about when the headline doesn't name them | context | `context()` |

A new status is a `result` backed by a record of the change, such as a
`Transition` labelled with its new stage:
`:actor updated the status of :object to :result`.

<a id="actors"></a>

## Actors

| What happened | Actor |
|---|---|
| a person did it | that person, even on a device or integration paired by someone else |
| a staffed shared device (a front desk) | the person on duty; the device is the `generator`, its place the `location` |
| a self-service device (a kiosk) | the person who used it; the device is the `generator` |
| the app did it on its own: a roll-up, a sync, a reminder, a pay link or saved card payment | the app's own [party](/recording/parties-and-anonymous-actors), declared once with its icon |
| a visitor gave their name and the app keeps a record of them | that record |
| a visitor gave their name and the app keeps no record | a party named by the name they gave |
| nobody known | `anonymously()`, with an `anonymousHeadline()` |

A mechanism is never an actor: no `Scheduler`, `Website`, `Door` or
`Public booking`.

<a id="payments"></a>

### Payments

| What happened | Actor | Verb | Headline |
|---|---|---|---|
| arrived on its own, settles the invoice | the app | `pay` | Trowel marked Invoice INV-0042 as paid |
| a person entered it, settles the invoice | that person | `pay` | Nadia K. marked Invoice INV-0042 as paid |
| a part payment | whoever acted | `pay` | Nadia K. recorded a $1,000.00 payment on Invoice INV-0042 |

<a id="bodies"></a>

## Bodies

A row's body is the bodies of its [featured](/basics/recording-activities#featuring-another-role)
entity. A fact reaches the reader in exactly one of three ways:

| The fact | Where it goes |
|---|---|
| belongs to a record the activity involves | that record's `toFeed()` body, with the verb featuring its role |
| a name with no record, or a part payment's amount | a headline binding: `:actor renamed :object from :old to :new` |
| a date, time or amount with no record, frozen at the event | a new record of the change, such as a `Reschedule`, in the `result` role |

Every key in `data()` appears in a headline or body, or is removed. A body
carries the two to four facts that make its row's point, leads with the
record's type word and number, and repeats nothing the headline or timestamp
says:

| Row | Body |
|---|---|
| Estimate delivered | `Estimate #1017 · $4,200.00` / `To lena@maplestreetbakery.ca by email` |
| Invoice paid | `Invoice INV-0042 · $4,200.00 · Card · Paid in full` |
| Status to Done | `2 visits · 3 crew · 18.5 h logged` |
| Comment, note, post | the whole text, as `Prose` or `Excerpt` |

Times are recorded as instants and shown in the tenant's time zone, or the
user's when the app has a per-user setting. A body with nothing the row needs
is no body: the verb calls `withoutFeature()`.

<a id="groups"></a>

## Groups

| Situation | Record | Declare |
|---|---|---|
| one action on many records: a bulk create, an import, photos, vaccines in one visit | one activity with `objects($records)` | nothing more: the type's headline and noun word it. [Composite headlines](/shaping/composites#headlines-for-a-composite) are keyed by verb alone, so declare them only for a verb no other type uses |
| separate actions that repeat | one activity each | a [group headline](/shaping/aggregation#defining-group-headlines) per axis: `repeat()`, `actors()`, `object()` |

- Every object type has a `noun()`, so no feed reads "items".
- A group headline names every role all its members share that the one-row headline names, and no fact only some share.
- `:count` counts activities, or a composite's members. Name what was counted: `:count order placements`, when one record repeats.

<a id="audiences"></a>

## Audiences

A feed sends each entry whole: every participant's label, data and bodies, and
the activity's bindings, whether or not the screen draws them. Give each
audience its own [named feed](/retrieving/named-feeds), authorize it where it is
read, and list its verbs:

```php memo="app/Feeds/MemberFeed.php"
<?php

namespace App\Feeds;

use App\Models\Guest;
use App\Models\Invoice;
use App\Models\MailItem;
use App\Models\Member;
use App\Models\Visit;
use Storyfeed\Feed;
use Storyfeed\FeedBuilder;

class MemberFeed extends Feed
{
    public function __construct(protected Member $member) {}

    public function define(FeedBuilder $feed): void
    {
        $feed->only(['arrive', 'leave', 'log', 'collect', 'expect', 'pay'])
            ->except(['sync', 'adjust'])
            ->objectType([Visit::class, MailItem::class, Guest::class, Invoice::class])
            ->log();
    }

    protected function scope(FeedBuilder $feed): void
    {
        $feed->involvingDirectly($this->member);
    }
}
```

```php memo="app/Feeds/FrontDeskFeed.php"
<?php

namespace App\Feeds;

use App\Models\Location;
use App\Models\MailItem;
use App\Models\Visit;
use Storyfeed\Feed;
use Storyfeed\FeedBuilder;

class FrontDeskFeed extends Feed
{
    public function __construct(protected Location $location) {}

    public function define(FeedBuilder $feed): void
    {
        $feed->only(['arrive', 'leave', 'log', 'collect'])
            ->objectType([Visit::class, MailItem::class])
            ->live();
    }

    protected function scope(FeedBuilder $feed): void
    {
        $feed->location($this->location) // recorded with ->at($location)
            ->query(fn ($query) => $query->where('published_at', '>=', today($this->location->timezone)));
    }
}
```

| Rule | Why |
|---|---|
| Every feed for anyone but full-access staff uses `only()`. Full-access staff feeds declare `unrestricted()`. | A verb nobody listed stays off, so a new verb never leaks. |
| Every restricted feed names each verb in `only()` or `except()`. | `storyfeed:doctor` reports `feeds.unclassified` for a verb no restricted feed names. |
| Every restricted feed lists its object types with `objectType()`. | One-word verbs are shared across types: `cancel` covers a booking and a membership. |
| A person's own feed is `involvingDirectly()`, never `involving()` alone. | `involving()` also matches every activity whose recorded parents reach them. |
| The reader fills a role on every row they may read. | `involvingDirectly()` matches roles only; record a customer who didn't act as `context`. |
| A value one audience may not read is in no label, `data()` or binding of a verb another audience's feed lists. | Labels read the same on every feed; core filters activities, never fields. |
| A shared device reads with its own permissions, at its own location. | It never borrows the account that paired it. |

Read a feed class with `make()`: `MemberFeed::make($member)->cursorPaginate(20)`.

<a id="records-private-to-one-audience"></a>

### Records Private to One Audience

A note that can be marked internal is one model with a flag, recorded as one
fact: `create` on the note. Each audience's feed leaves out the notes it may not
read, using the model's own scope:

```php memo="app/Providers/AppServiceProvider.php" at="boot()"
use App\Models\Estimate;
use App\Models\Invoice;
use App\Models\Note;
use Storyfeed\Facades\Storyfeed;
use Storyfeed\FeedBuilder;
use Storyfeed\Models\Builders\ActivityBuilder;

Storyfeed::feeds([
    'customer' => fn (FeedBuilder $feed) => $feed
        ->only(['create', 'deliver', 'accept', 'pay'])
        ->objectType([Note::class, Estimate::class, Invoice::class])
        ->query(fn (ActivityBuilder $query) => $query
            // whereNot(whereHasMorph()): whereDoesntHaveMorph() would also drop every row that isn't a note.
            ->whereNot(fn ($q) => $q->whereHasMorph('object', [Note::class], fn ($note) => $note->internal()))
            ->whereNot(fn ($q) => $q->whereHasMorph('target', [Note::class], fn ($note) => $note->internal()))),
]);
```

| Rule | Why |
|---|---|
| The flag lives on the model, never in the activity's `data()`. | The feed reads it when it is read, so a note marked internal later leaves the customer feed too. |
| Filter every role the record can fill. | A reply to an internal note carries that note as its `target`. |
| Test the payload: publish a shared and an internal note, and assert only the first is in the customer feed. | `storyfeed:doctor` and `FeedAudience` cannot read a `query()` callback. |

Once a filtered note is deleted, its rows point at a
[tombstone](/maintenance/deleted-models) and the scope no longer matches them,
so the feed shows the row without the note's label or text.

