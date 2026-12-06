# Changelog

## Unreleased [3.2.1]

### [3.2.1]

#### Changes

- [Fixed]   first on the account search collections (messages, contacts, appointments, tasks, documents) no longer keeps a limit of 1 for the following requests of the collection

## Released [3.2.0]

### [3.2.0] 2026-12

#### Upgrading from 3.1

- **The Zimbra attributes are declared in the classes.** `Account`, `Resource`, `Cos`, `Domain`, `Server` and
  `DistributionList` declare their attributes with `zimbra_attr` (the list of the removed
  `zimbra-attrs.csv`): the accessors exist as soon as the class is loaded, without creating a `Cluster`.
- **Custom attributes:** a custom CSV file (`zimbra_attributes_path=`) is replaced by `zimbra_attr`, for example
  `Zm::Client::Account.zimbra_attr :employeeNumber` (`readonly: true` for an attribute that must never be sent).
- **Deprecated, removed in 4.0:** `Cluster#zimbra_attributes` (rebuilt from the classes, the attribute `type` is
  always nil), `ClusterConfig#zimbra_attributes_path` (returns nil) and `ClusterConfig#zimbra_attributes_path=`
  (ignored) print a warning on first use. `Base::ZimbraAttributesCollection` and `Base::ZimbraAttribute` go with them.
  Use `Zm::Client::Account.zimbra_attrs`, `zimbra_attrs_readonly` and `attrs_write` instead.
- **The `csv` gem is no longer a dependency.**
- **`ClusterConfig#zimbra_version` is deprecated, removed in 4.0.** It was not used by the gem. The accessor and the
  `zimbra_version` parameter print a warning on first use. `Cluster#version` no longer starts with this value (`8.8.15`
  by default): it is `nil` until `Cluster#infos!` reads the server version.
- **`modify!` sends only the changed attributes.** On `Account`, `Resource`, `Cos`, `Domain` and `DistributionList`,
  `modify!` (and `save!` on a recorded object) sends only the writable attributes assigned through their setter since
  the object was loaded, created or modified, instead of every attribute set on the object. Without change it sends no
  request and returns `false`. A value changed in place (`account.zimbraMailForwardingAddress << 'x@domain.tld'`) is
  not seen: assign a new value or call `zimbra_attr_will_change!(:zimbraMailForwardingAddress)`. Setting an attribute
  to `nil` or `[]` now clears it on the server. An attribute set with `instance_variable_set` is no longer sent by
  `modify!` (it still is by `create!`). `modify!(force: true)` keeps the 3.1 behavior and sends every writable
  attribute set on the object.
- **`update!` sends only the values different from the object.** A Zimbra attribute whose value equals the one of the
  object (`'1024'` equals `1024`, `'a'` equals `['a']`) is not sent, unless it has a change pending through its
  setter. Without difference `update!` sends no request and returns `false`. `update!(..., force: true)` sends every
  given value as in 3.1.
- **`account.folders.ids` returns `MailboxItemID` objects instead of id strings.** Each one gives the folder id
  (`item_id`) and, for a folder of another mailbox, its mailbox id (`mailbox_id`). Use
  `account.folders.ids.map(&:item_id)` to get the 3.1 strings back (a remote folder id loses its `<mailbox id>:`
  prefix, read it from `mailbox_id`).
- **`account.folders` forgets its query params after each request.** `view`, `tr`, `visible`, `needGranteeName` and
  `depth` (set by `where`, `message`, `contact`...) apply to the next request only: `account.folders.message.all`
  followed by `account.folders.all` now returns every folder, not only the mail folders. Set the params again before
  each request.
- **`FoldersBuilder#flatten` takes keyword arguments.** `flatten(folder, collector)` becomes
  `flatten(folder: folder, collector: collector)`. Without `folder:` it builds the tree from the response (`make`)
  instead of reusing the root of a previous `make`.
- **`MountPointsCollection#root` is removed.** It was never set and always returned `nil`. Use
  `account.folders.tree` for the root folder.
- **`Account#cos` returns `nil` when `zimbraCOSId` is not set** instead of searching a COS without id. The account
  then uses the default COS of its domain (`zimbraDomainDefaultCOSId`): use `account.effective_cos` for the COS
  applied by Zimbra.

#### Changes

- [Changed] Declare the Zimbra attributes of Account, Resource, Cos, Domain, Server and DistributionList in the classes with zimbra_attr
- [Added]   Add Base::HasZimbraAttributes: zimbra_attr, zimbra_attrs, zimbra_attrs_writable, zimbra_attrs_readonly, attrs_write and attrs_write_ivars class methods, Server#attrs_write
- [Changed] Cluster.new no longer parses the attributes CSV file nor defines accessors
- [Changed] Jsns builders reuse the memoized attrs_write_ivars instead of mapping attrs_write on every request
- [Removed] Remove zimbra-attrs.csv and the csv dependency
- [Deprecated] Cluster#zimbra_attributes, ClusterConfig#zimbra_attributes_path and zimbra_attributes_path=, Base::ZimbraAttributesCollection and Base::ZimbraAttribute, removed in 4.0
- [Removed] Remove the zimbra attributes integration tests (covered by unit tests)
- [Changed] modify! of Account, Resource, Cos, Domain and DistributionList sends only the changed writable attributes, sends no request without change and clears the attributes set to nil or empty
- [Added]   modify!(force: true) sends every writable attribute set on the object, changed or not
- [Fixed]   Server#update! raised NoMethodError (do_update! was missing), it sends a ModifyServerRequest
- [Changed] update! of Account, Resource, Cos, Domain, DistributionList and Server sends only the Zimbra attributes whose value differs from the object, update!(force: true) sends them all
- [Added]   Changes tracking of the writable Zimbra attributes: zimbra_attrs_changed, zimbra_attrs_changed?, zimbra_attr_changed?, zimbra_attr_will_change! and clear_zimbra_attrs_changes, Base::HasZimbraAttributes.zimbra_attrs_ivars
- [Deprecated] ClusterConfig#zimbra_version, zimbra_version= and the zimbra_version parameter, not used, removed in 4.0
- [Changed] Cluster#version is nil until Cluster#infos! instead of ClusterConfig#zimbra_version
- [Changed] Jsns initializers set the Zimbra attributes directly instead of calling their setter
- [Changed] Account, Resource, Cos, Domain and DistributionList jsns builders share Base::ZimbraAttrsJsns
- [Fixed]   FoldersBuilder computes absFolderPath from the parent folder when GetFolderResponse has none (old Zimbra versions)
- [Fixed]   FolderJsnsInitializer keeps the :folder type when the response has no type instead of setting it to nil
- [Fixed]   AccountSearchObjectsCollection#ids (messages.ids...) always returned [], ObjectsBuilder#ids read a :Body key already removed by invoke
- [Fixed]   ContactJsnsInitializer keeps the custom contact attributes as instance variables (sent back by save!) instead of losing them, no more NoMethodError raised and rescued for every contact
- [Fixed]   AdminObjectsCollection#find_each keeps the query params (ldap, order, attrs...) for its pages instead of resetting them with count
- [Fixed]   SoapBaseConnector#target_invoke no longer changes the shared SoapContext, the target server is set in the request only (concurrent requests of other threads could be sent to the target server)
- [Changed] BaseJsnsInitializer reads the attributes of the response in one pass without building an intermediate Hash (about 25% faster, half the allocations)
- [Changed] Cluster#domain_key memoizes the domain keys read from the server (one GetDomainRequest per domain instead of one per preauth login)
- [Added]   Cluster#clear_domain_keys
- [Changed] LogFilter.filter masks the secrets in one pass with a single regexp instead of four (about 2 times faster, half the memory on large debug logs)
- [Changed] FileStore#normalize_key splits the key with scan (about 4 times faster, 22 allocations per key instead of 329), the cache paths are unchanged
- [Changed] faraday and openssl are no longer required with the gem but with the first connector, require 'zm-ruby-client' takes about 12 ms and 1 MB instead of 90 ms and 13 MB
- [Added]   Zm::Connector::SSL_VERIFY_PEER
- [Changed] Cache keys are hashed with Digest::SHA256 instead of OpenSSL::Digest::SHA256 (same keys)
- [Fixed]   ClusterConfig reads log_path from the Hash or the config file, it was ignored and the logs went to $stdout
- [Added]   ClusterConfig reads log_level (Integer, or a name such as 'debug' or :warn) and colorize_logging (true only) from the Hash or the config file
- [Changed] ClusterConfig#log_level= accepts a level name ('debug', :warn) and raises ArgumentError for an invalid level
- [Fixed]   ClusterConfig.new and init_from_h no longer empty the given Hash (a frozen Hash raised FrozenError)
- [Fixed]   ClusterConfig#log_path= redirects the logger already created (and used by the connectors and the cache) instead of being ignored, nil or File::NULL disable the logs, only a file opened by the logger is closed
- [Added]   ZmLogger#log_path=
- [Fixed]   ClusterConfig#colorize_logging= turns the colors on or off on the logger already created instead of being ignored
- [Changed] ZmLogger#colorize! sets a flag instead of extending the logger with ZmLogger::ZmLoggerColorized (still available), the colors can be turned off
- [Added]   ZmLogger#colorize=, ZmLogger#colorize?, ZmLogger::ZmLoggerColors
- [Added]   FoldersCollection#all returns a FoldersResponse (an Array) with messages, appointments, contacts, tasks, documents, immutables and by_view
- [Added]   FoldersCollection#tree returns the root folder with its children (Folder#folders)
- [Changed] FoldersCollection#ids returns MailboxItemID objects instead of id strings
- [Changed] FoldersCollection resets its query params (view, tr, visible, needGranteeName, depth) after each request, they no longer apply to the following requests
- [Added]   MailboxItemID.create parses a remote id ("257" or "<mailbox id>:257")
- [Changed] FoldersBuilder#flatten takes keyword arguments (folder:, collector:), folder defaults to the tree built by make
- [Added]   MountPointsCollection#all returns a MountPointsResponse (an Array) with messages, appointments, contacts, tasks, documents and by_view
- [Added]   FolderViewFilters, the filters by view shared by FoldersResponse and MountPointsResponse
- [Removed] MountPointsCollection#root, never set (always nil)
- [Added]   AdminObjectsCollection#find_in_batches yields each page of the search (an Array of limit objects at most), find_each is built on it
- [Fixed]   AdminObjectsCollection#find_each resets the query params and the ldap filter when the block raises, the collection kept them for the next request
- [Changed] AdminObjectsCollection#find_each stops at the first empty page and returns nil
- [Added]   AdminObjectsCollection#all and find_in_batches return a Base::AdminObjectsResponse (an Array) with update_all! and delete_all!
- [Added]   AccountsCollection#all and find_in_batches return an AccountsResponse: by_server groups the accounts by zimbraMailHost (an AccountsResponse per server), statuses counts them by zimbraAccountStatus
- [Added]   ResourcesCollection#all and find_in_batches return a ResourcesResponse: locations and equipments select the resources by zimbraCalResType (a ResourcesResponse each)
- [Added]   DistributionListsCollection#all and find_in_batches return a DistributionListsResponse: groups (zimbraMailStatus disabled) and mailing_lists (enabled) select the lists (a DistributionListsResponse each)
- [Added]   ServersCollection#all returns a ServersResponse: with_service, mailbox_servers, mta_servers, proxy_servers and ldap_servers select the servers by zimbraServiceEnabled, by_service groups them by enabled service
- [Added]   DomainsCollection#all and find_in_batches return a DomainsResponse: locals and aliases select the domains by zimbraDomainType, statuses counts them by zimbraDomainStatus
- [Added]   Domain::LOCAL and Domain::ALIAS
- [Added]   CosesCollection#all and find_in_batches return a CosesResponse: with_server and by_server select or group the classes of service by zimbraMailHostPool, unlimited_quotas selects those with a zimbraMailQuota of 0
- [Added]   BackupsCollection#all returns a BackupsResponse (an Array) with fulls and incrementals
- [Added]   FolderGrantsCollection#accounts, distribution_lists, domains, publics, externals and keys select the grants by grantee type
- [Added]   FolderRetentionPoliciesCollection#keeps and purges select the retention policies by policy
- [Fixed]   FolderJsnsInitializer loads the retention policies of GetFolderResponse, they were always ignored (the retentionPolicy element is a Hash, not an Array)
- [Fixed]   FolderRetentionPolicy#keep? and purge? accept a policy given as a String ('keep', 'purge')
- [Added]   ContactMembersCollection#internals, shared, frees and ldaps select the members of a contact group by type
- [Changed] ContactMembersCollection delegates to all through MissingMethodStaticCollection (each, map, select...) like the other static collections
- [Added]   sig: ContactMember and ContactMembersCollection
- [Added]   Account#cos= and Domain#cos= set the COS and its id (zimbraCOSId, zimbraDomainDefaultCOSId), nil clears it, raise ArgumentError for an object that is not a recorded Cos
- [Changed] Account#cos returns nil when zimbraCOSId is not set
- [Fixed]   Account#cos and Domain#cos read the COS again when its id changed, they returned the memoized COS of the previous id
- [Added]   Base::HasCos: has_cos defines cos and cos= from the attribute holding the COS id, used by Account, Resource and Domain
- [Added]   Resource#cos and Resource#cos=
- [Added]   Account#reset_to_cos!(cos: effective_cos) and Resource#reset_to_cos! clear (ModifyAccountRequest, ModifyCalendarResourceRequest) the attributes of the account or resource with the same value as the COS, so that they inherit it again, and return their names. They compare the attributes loaded on the object: load it with ldap (applyCos=0)
- [Added]   Account#effective_cos and Resource#effective_cos return the COS applied by Zimbra: their own COS, else the default COS of their domain, else the "default" COS
- [Fixed]   DistributionList#memberships always returned an empty list (it read a :Body key already removed by invoke) and sent an account element instead of dl in GetDistributionListMembershipRequest

## Released [3.1.1]

### [3.1.1] 2026-11

#### Changes

- [Changed] Folder#add_message returns a Zm::Client::Message built from AddMsgResponse instead of the raw SOAP response
- [Fixed]   MessageJsnsInitializer no longer raises NoMethodError when the response has no recipients (e)

## Released [3.1.0]

### [3.1.0] 2026-07

#### Upgrading from 3.0

- **Ruby 3.3 or newer is required.**
- **Only `require 'zm-ruby-client'` is supported.** Files were moved and are now autoloaded: requiring internal
  files (`zm/client/...`) no longer works.
- **Error classes moved from `Zm::Client` to `Zm::Error`.** The 3.0 names still work in 3.1 but print a deprecation
  warning on first use and will be removed in 4.0. Update your `rescue` clauses:

  | 3.0 (deprecated) | 3.1 |
  |---|---|
  | `Zm::Client::ZmError` | `Zm::Error::ZmError` |
  | `Zm::Client::SoapError` | `Zm::Error::SoapError` |
  | `Zm::Client::AuthError` | `Zm::Error::AuthError` |
  | `Zm::Client::RestError` | `Zm::Error::RestError` |

- **Network failures raise `Zm::Error::ConnectionError`** (a `Zm::Error::ZmError`) instead of Faraday errors
  (`Faraday::ConnectionFailed`, `Faraday::TimeoutError`, `Faraday::SSLError`). The Faraday error is kept as `cause`.
- **Low-level classes moved out of `Zm::Client`.** The 3.0 names are deprecated the same way:

  | 3.0 (deprecated) | 3.1 |
  |---|---|
  | `Zm::Client::SoapAdminConnector`, `SoapAccountConnector`, `SoapBaseConnector`, `RestConnector` | `Zm::Connector::*` |
  | `Zm::Client::SoapElement`, `SoapConstants`, `SoapAdminConstants`, `SoapAccountConstants`, `SoapMailConstants` | `Zm::SoapRequest::*` |
  | `Zm::Client::SoapUtils` | `Zm::Utils::SearchUtils` |
  | `Zm::Client::Regex`, `ContentType`, `ContentPart` | `Zm::Utils::*` |

- **Renamed without alias:** the top-level `GroupContact` and `DocumentFolder` modules are now
  `Zm::Client::ModGroupContact` and `Zm::Client::ModDocumentFolder`.
- **Removed constants:** `Zm::Client::ShareType`, `FolderType`, `SearchType`, `BackupTypes`, `CountTypes`, `COMMA` and
  `DOUBLEPOINT`. Use the plain values instead, for example `cluster.count_object(:account)` or
  `cluster.count_object('account')`.
- **`ZimbraAttribute` keeps only `name`, `type`, `immutable?` and `objects_scope`** (plus the `is_*_scoped?`
  predicates): `optionalIn`, `requiredIn`, `flags`, `cardinality`, `callback`, `value`, `max`, `min` and `since` were
  removed, as well as `ZimbraAttributesCollection#all_versioned`. The attributes catalog is read from the CSV file only
  (`zimbra-attrs.json` was removed from the gem).
- **Cache:** only read requests (`Get*`, `Search*`, `Count*`) are cached and entries are stored with msgpack. Entries
  written by 3.0 are ignored: you can delete the old `file_store` directory.
- **Stricter arguments:** `Utils.format_email` raises `ArgumentError` on a nil, non-String or blank email, and
  distribution list members `add!`/`remove!` raise `ArgumentError` on nil instead of returning false.
- **`clone` no longer shares collections with the original:** a cloned distribution list starts with empty `members`
  and `owners` (aliases are rebuilt from `zimbraMailAlias`).
- **`Contact#l` is a String** (`'7'` for a new contact), like the other mailbox items.
- TLS certificates are still not verified by default: set `ssl_verify` to enable it.

#### Changes

- [Added]   Deprecated aliases for the 3.0 names moved out of Zm::Client (error classes, connectors, SoapElement, SOAP constants, SoapUtils, Regex, ContentType, ContentPart): they print a warning on first use and will be removed in 4.0
- [Fixed]   Cluster#count_object accepts a String again ('account', as in 3.0) as well as a Symbol
- [Added]   Add live CRUD tests (accounts, account folders, appointments, contacts, identities, messages, signatures and tags, resources, distribution lists, domains, coses) against a real server in test/live, rake test:live task configured by ZIMBRA_ADMIN_URL, ZIMBRA_ADMIN_LOGIN and ZIMBRA_ADMIN_PASSWORD
- [Fixed]   ContactJsnsBuilder no longer sends internal instance variables (updated, token, tags, folder, shared account ids) as contact attributes
- [Fixed]   GroupContactJsnsBuilder: to_create and to_patch raised NameError, the folder is read from l, members are sent without op on creation
- [Fixed]   MessageFlagsCollection: read!, unread!, flag! and unflag! raised NoMethodError (soap_connector called on the message instead of its account)
- [Changed] MessageFlagsCollection: read!, unread!, flag! and unflag! update the message flags (f) after the request
- [Fixed]   Contact: the default folder (l) is set through l= and is a String like the other mailbox items
- [Fixed]   Base::Object#clone: the copy no longer shares the memoized jsns builder and collections of the original (a clone of a created identity or cos sent the original name), and no longer raises when the original has no id
- [Added]   Add RBS signatures for the public API in sig/ (cluster, config, errors, admin objects and collections, mailbox entry points), rake rbs:validate and rbs:test tasks
- [Added]   Add massive update and delete in admin collection classes
- [Added]   Add optional TLS certificate verification in ClusterConfig (ssl_verify, ssl_ca_file, ssl_ca_path), disabled by default
- [Changed] Cache only read SOAP requests (Get*, Search*, Count*): write and auth requests are no longer replayed from cache
- [Changed] Store cache entries with msgpack only (no Marshal), cache files created with 0600 and directories with 0700: existing cache entries are ignored
- [Fixed]   Mask passwords, preauth and auth tokens in debug and verbose HTTP logs
- [Changed] Raise Zm::Error::ConnectionError (original Faraday error as cause) on connection failure, timeout and SSL error instead of Faraday errors
- [Fixed]   REST download and read error messages were always empty (streamed body), error pages are no longer written to the destination file
- [Fixed]   Alias, distribution list member and owner add!/remove! raised FrozenError on frozen emails and mutated the given strings
- [Changed] Utils.format_email raises ArgumentError on nil, non-String or blank email instead of NoMethodError
- [Fixed]   Delegated account connector shared the cluster SOAP context: every following admin request carried the account header
- [Fixed]   Server#mailboxes and AccountsCollection#quotas left the target server set on the cluster admin connector
- [Fixed]   MessagesCollection#find_each(secure: true) looped forever when the search request failed
- [Changed] Replace require by autoload to reduce memory usage
- [Changed] Share the Zimbra attributes catalog between clusters using the same attributes file (CSV parsed and accessors defined once)
- [Changed] ZimbraAttribute keeps only name, type, immutable? and objects_scope (catalog memory reduced by about 65%): optionalIn, requiredIn, flags, cardinality, callback, value, max, min and since readers removed
- [Removed] Remove unused zimbra-attrs.json file from the gem
- [Removed] Remove ZimbraAttributesCollection#all_versioned (never set, always nil)
- [Changed] Reduce allocations when building objects from SOAP responses (about 90% fewer for accounts)
- [Changed] Autoload cache stores and msgpack: the default null_store no longer loads msgpack and FileStore (about 1.2 MB less)
- [Added]   Add Zm::Support::Cache.storage(key), registered_storage may now hold constant names (Symbol) instead of classes
- [Fixed]   Autoload ClusterConfigError and ClusterConfigDomain (NameError when referenced before ClusterConfig was loaded)
- [Fixed]   Autoload Attachment and DlMembership (NameError when referenced before their collection was loaded)
- [Fixed]   Require time explicitly: Time.parse (created_at, last_logon, appointments) only worked because csv loaded it
- [Fixed]   DistributionListMembersCollection add!/remove! raise ArgumentError on nil instead of returning false
- [Changed] Change code structure files
- [Changed] Add secure option in messages find_each method
- [Changed] Require Ruby 3.3 minimum
- [Changed] Add csv and logger dependencies, remove bundler dependency, pin dependency major versions
- [Fixed]   Fix default zimbra attributes file path in ClusterConfig
- [Fixed]   Remove duplicated Recipient class in MessageRecipients
- [Fixed]   Rename TagBuilder to TagsBuilder to match autoload (account tags raised NameError)
- [Fixed]   Remove duplicated attribute accessors in SearchFolder
- [Fixed]   Accept keyword attributes in admin update!, update_all! and mass_update! (local_transport! raised ArgumentError)
- [Fixed]   Rescue Zm::Error::SoapError in mass_update! and mass_delete! (onerror option raised NameError)
- [Changed] Fix indentation in several collection classes

## Released [3.0.0]

### [3.0.0] 2025-12(27)

- [Changed] Move token metadata decoder in token class
- [Changed] Move logger in ClusterConfig class
- [Added]   Add color in logger
- [Added]   Add NoOpRequest for Mailbox object as alive? method
- [Changed] Remove @all memorization
- [Added]   Add BatchRequest on Cluster and Account class
- [Changed] Authorize array and undetermined parameters for add! and remove! methods
- [Changed] Memory optimization in object initializers
- [Changed] Replace FolderDefault as Data object
- [Changed] Modify config admin and public url format
- [Added]   Can access mailbox objects without mailbox login