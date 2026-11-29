# Integrations

[Documentation home](../README.md) | [Framework](README.md) | [First-party packages](../packages/README.md)

## Contents

- [Using integrations](#using-integrations)
- [Integration configuration](#integration-configuration)
- [OAuth connection settings](#oauth-connection-settings)
- [External record integrations](#external-record-integrations)
- [Integration examples](#integration-examples)
- [Package-specific guides](#package-specific-guides)

## Using integrations

Resolve a registered integration and check its local readiness before use:

```php
use MM\Meros\Facades\Integrations;

$integration = Integrations::connect('mailchimp');
if ($integration->ready('marketing')) {
    $audiences = $integration->getAudiences();
}
```

The facade resolves the `MM\Meros\Registers\Integrations` register. `connect()`
accepts a registered identifier, an integration class, or a unique
snake-case class name. It returns the integration even when it is not ready and
throws an `InvalidArgumentException` for unknown or ambiguous names. Readiness
checks the enabled setting and integration-specific prerequisites in the current
environment; OAuth integrations require a connected record and access token for
the current environment. It does not contact the remote service or guarantee that
the next request will succeed. API request boundaries must enforce readiness too;
existing integration-specific facades remain available but are deprecated.

Integration authors can override `isReady(?string $capability): bool` for
additional local checks. Call `parent::isReady($capability)` when extending an
integration with its own prerequisites. The base implementation checks only the
enabled state and rejects unsupported capabilities. OAuth connections are loaded
when needed, rather than when an integration is initialized. If the framework's
external-connections table is missing, OAuth integrations report not ready and log
the problem; the integration page also displays an installation notice. Other
database errors are not treated as missing connections.

## Integration configuration

Theme configuration can override package defaults in `config/integrations.php`:

```php
return [
    'meros_email_connectors_mailchimp' => [
        'force_enabled' => true,
    ],
];
```

`force_enabled` forces the integration on and disables its enable switch in
wp-admin without changing the saved switch value. Removing it restores the saved
state. It does not configure credentials or guarantee that the integration is ready.
Mailchimp's default `allow_configuration` is `true`, so its settings remain
editable in wp-admin.

When `allow_configuration` is `false`, configured settings are loaded when the
integration initializes and shown as read-only in wp-admin. Configuration values
take precedence over saved values; settings not present in the configuration
remain editable. Environment-specific values override shared values.

For an integration with multiple environments, set
`'allow_environment_switching' => false` to disable the wp-admin environment
selector and reject environment switch requests. The current saved environment
is retained; `site_environment` supplies the default when none is saved.
Temporary environment selection by the integration CLI is unaffected.

## OAuth connection settings

OAuth integrations extend `Integration` and use the `UsesOAuth` trait. Mail
integrations implement `Mailer`; CRM integrations implement `CRM`. `CRM` extends
`ExternalRecords`, so CRM providers use the `QueriesExternalRecords` trait.
Other integrations can implement `ExternalRecords` and use that trait without
being categorized as CRM. Integrations that are neither mail nor CRM use the
general category.

Add custom settings in `configure()`. Use `key()` for credentials
(encrypted and displayed as a password by default) and `stringSetting()` for
other text, email or URL fields. Both accept an optional field type and options;
`key()` also accepts an encryption flag. Complex settings can still be added
through the settings container.
When extending another integration, call `parent::configure()` to retain its
settings. Built-in OAuth and external-record settings are registered after `configure()`.

Override `settingsOrder()` to specify unsuffixed setting names in display order,
including built-in settings. The environment selector remains first; settings not
listed follow in their original relative order. Each setting's environment-specific
fields stay together.

```php
protected function settingsOrder(): array {
    return ['base_url', 'client_id', 'client_secret', 'queryable_objects'];
}
```

OAuth integrations register required, encrypted client ID and client secret
settings by default. A base URL is not registered automatically. Mark any
additional setting's field as required to require a value before connecting:

```php
$this->stringSetting('base_url', 'Base URL', 'Provider API URL.', 'url', [
    'required' => true,
]);
```

This also works for fields created through `settings()->add()` using
`$setting->field(...)->required()`. The Connect button and direct authorization
requests check only the current environment's required fields. Empty strings,
empty arrays and null are missing; `false` and `0` are valid values. Required
fields in other environments do not block connecting. Only administrators can
connect, and a connected record also hides the button.

`UsesOAuth` standardizes the **authorization-code grant**, not every OAuth grant.
Providers must implement `getAuthorizationUrl()` and `getTokenRequestEndpoint()`;
the refresh endpoint defaults to the token endpoint. Standard token responses with
`expires_in` are converted to an expiry timestamp automatically. Override
`authorizationScopes()` to request scopes. Override `tokenAuthenticationMethod()` to return
`client_secret_basic` for HTTP Basic client authentication or `none` for a public
client. Public clients do not register or require a secret and automatically use
PKCE. The default is `client_secret_post`. Override `getTokenRequestFormat()` to
return `json` if the token endpoint requires JSON rather than form encoding.
Other protected methods allow provider-specific endpoints, parameters or response
formats. The return URL is generated automatically, displayed on the integration
page for copying into the provider's OAuth configuration, and is not a setting.

Connections are site-wide, with one active connection per integration environment.
Only administrators can start, complete or revoke authorization; the administrator
who connected is retained on the connection record.

The framework's external-connections table is installed with a unique constraint
on integration and environment. Existing development installations using the old
schema must reinstall the table; back up any connections first, as reinstalling
removes them. Token refreshes lock the connection row and reuse a newer token if
another request has already refreshed it. A transient OAuth failure is logged
without disabling an otherwise connected record; a confirmed invalid refresh
grant marks it expired.

## External record integrations

`QueriesExternalRecords` registers the `queryable_objects` setting and implements the shared fluent
selection API, including `records()`, `record()`, `where()`, `limit()`, `get()`,
`create()` and `update()`. Each selector returns an independent
`MM\Meros\Support\ExternalQuery`; query operations belong to that object, not the
singleton integration. Implement `getExternalRecords(array $query, bool|array $collect)`,
`createExternalRecord(array $query, array $data)`, `updateExternalRecord(array $query, array $data)`
and `loadExternalObjectFields(string $objectName)` for the provider. The query contains
`object`, `recordId`, `wheres` and `limit`; use `getQueryableObject()` to resolve
configured names and nicknames. Override `defaultExternalObjectFields()` and
`requiredExternalObjectFields()` when the provider needs default or mandatory fields.

For provider reads, `get(false)` must return an associative array for a single
item or a list of associative arrays for multiple items. With the default `get()`,
return an object for one item or an Illuminate collection for multiple items.
Return `null` on failure. `first(false)` returns the first item as an array, and
`first()` returns it as an object; both return `null` if no item is found. The
shared implementation uses `get(false)`, including for a selected record ID.
Providers can override `getFirstExternalRecord(array $query, bool $asObject)` when
they have a more efficient equivalent. The shared `queryableObjects()->get(false)`
returns a map keyed by object name rather than a list.

The shared setting uses `object_name`, `object_nickname`, `object_fields`,
`object_update_fields` and `fields_cache` row keys. Salesforce's previous
`sf_queryable_objects` setting and its `sf_`-prefixed row keys are not migrated;
existing objects must be configured again in the new setting.

## Integration examples

### General integration with an API key

This example registers an encrypted key. The provider-specific request method
should check readiness and report failures, as appropriate for its API.

```php
use MM\Meros\Contracts\Features\Integrations\Integration;

class ExampleApi extends Integration {
    /** @return void */
    protected function configure(): void {
        $this->key('api_key', 'API key', 'Key issued by the provider.');
    }

    /**
     * @param string|null $capability
     * @return bool
     */
    protected function isReady(?string $capability): bool {
        $key = $this->settings('api_key', true);
        return parent::isReady($capability) && is_string($key) && trim($key) !== '';
    }
}
```

### OAuth authorization-code provider

Register this integration with your provider, then configure the credentials and
copy its displayed Return URL into the external application:

```php
use MM\Meros\Contracts\Features\Integrations\Integration;
use MM\Meros\Contracts\Features\Integrations\Concerns\UsesOAuth;

class ExampleOAuth extends Integration {
    use UsesOAuth;

    /** @return string */
    protected function getAuthorizationUrl(): string {
        return 'https://provider.example/oauth/authorize';
    }

    /** @return string */
    protected function getTokenRequestEndpoint(): string {
        return 'https://provider.example/oauth/token';
    }

    /** @return array<string> */
    protected function authorizationScopes(): array {
        return ['read', 'write'];
    }
}
```

For a public client, override `tokenAuthenticationMethod()` to return `none`;
PKCE is then enabled automatically. Confidential providers can call
`$this->usePKCE()` in `configure()` when they support PKCE.

### Sending mail

`Mailer` integrations share a common calling convention. For example:

```php
use MM\Meros\Facades\Integrations;

$mailer = Integrations::connect('microsoft365');
if ($mailer->ready()) {
    $accepted = $mailer->sendMail(
        ['recipient@example.com'],
        'Hello',
        '<p>Message body</p>',
        [],
        [],
        true
    );
}
```

The returned boolean indicates provider acceptance, not delivery.

### Querying and writing CRM records

Configure `Contact` as a queryable Salesforce object first:

```php
use MM\Meros\Facades\Integrations;

$crm = Integrations::connect('salesforce');
if ($crm->ready()) {
    $contacts = $crm->records('Contact')->where('Email', 'example@example.com');
    $accounts = $crm->records('Account')->limit(10);
    $first = $contacts->first(); // Does not inherit the Account selection.
    $records = $accounts->get(false); // List of arrays.

    $created = $crm->records('Contact')->create(['LastName' => 'Example']);
    if ($created !== null) {
        $updated = $crm->record('Contact', $created->id)->update(['LastName' => 'Updated']);
    }
}
```

The `Account` example also requires `Account` in Queryable Objects. A selected
ID is honored by both `get()` and `first()`.

### Integration-backed lookup fields

An integration can implement `ResolvesLookupOptions` using `records()` and
`find()` from `QueriesExternalRecords`. A lookup field selects it by registered
identifier, without a provider-specific facade:

```php
use MM\Meros\App\Components\Fields\Lookup;

class ContactLookup extends Lookup {
    protected string $object = 'Contact';
    protected string $labelledBy = 'Name';

    protected function configure(): void {
        $this->integration('salesforce');
        $this->key('Id');
    }
}
```

`records()` returns an `ExternalQuery`; searching applies the lookup's filters,
search condition and limit, and expects a collection of records or `null` on
failure. `find()` resolves selected default values. The object and label/key
fields must be available to the integration. A failed search raises an error
rather than presenting an empty result as success.

## Package-specific guides

- [Salesforce readiness and operations](../packages/meros-crm/README.md)
- [Microsoft 365 and Mailchimp](../packages/meros-email-connectors/README.md)
- [Testing integrations and package boot](testing/package-developers.md)
