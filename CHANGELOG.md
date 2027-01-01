# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.2] - 2027-01-01

Security update: the package can no longer be installed with versions of its direct dependencies that have a known
security advisory. The code, the configuration and the public API are unchanged.

### Security
- `guzzlehttp/psr7` is required as `^2.13.4 || ^3.0` (was `^2.9 || ^3.0`) and `symfony/cache` as
  `^7.4.27 || ~8.1.15 || ^8.2.2` (was `^7.4 || ^8.0`), the first releases that fix the advisories published up to this
  date. Symfony 8.0 is end of life and no longer accepted.
- The package does not restrict Laravel beyond `^13.0`. Laravel releases before 13.46.0 have known advisories: update
  the framework and run `composer audit` in the application.

### Changed
- The development dependency `laravel/pint` is required as `^1.32.2`, which fixes an advisory.

## [0.2.1] - 2026-11-14

Supply-chain hardening; no change to the package's code or public API.

### Security
- A security policy (`SECURITY.md`): report vulnerabilities privately through GitHub security advisories.
- CI actions are pinned to commit SHAs, and Dependabot keeps them and the Composer dependencies up to date, with a
  cooldown before a new release is proposed.

## [0.2.0] - 2026-11-02

Runs on the core's 1.0 API freeze (`mtubis/html-translator` ^1.0) and keeps every OpenAI-compatible server usable
after the core's new JSON mode defaults.

### Added
- `json_mode` for the `gemini`, `ollama`, `vllm` and `lm_studio` drivers, passed to the core preset; unset, the
  preset's default applies. `json_object` brings back the 0.1 behaviour of `gemini`, `ollama` and `vllm` for a server
  without structured outputs (#20).

### Changed
- Requires `mtubis/html-translator` ^1.0 (was ^0.4); see the core's
  [UPGRADE-1.0.md](https://github.com/mtubis/html-translator/blob/main/UPGRADE-1.0.md) (#19). Two core changes reach
  every application:
  - Behaviour change: the `gemini`, `ollama` and `vllm` drivers send the answer schema (`json_schema`) instead of
    `json_object`; an older server without structured outputs answers HTTP 400.
  - A batch the model refuses is sent again in halves until the refused units are found (core ADR-0019), which costs
    further calls; token stats also count failed calls that reported usage, so totals may come out higher.
- Configuration errors quote offending values with the core's public `UntrustedText::quote()` instead of a copy of its
  rules; the messages are unchanged (#19).
- The `laravel_ai` driver is planned for 0.4 (was 0.3): 0.2 is the core 1.0 release, queues, events and Eloquent move
  to 0.3 (#23).

## [0.1.0] - 2026-10-14

First release: translate HTML with the configured providers and profiles through the `HtmlTranslation` facade or
`Contracts\TranslatesHtml`, from Artisan, and fake it in application tests. Built on `mtubis/html-translator` ^0.4;
decisions in [ADR-0001–0008](docs/adr/).

### Added
- Project skeleton: architecture, ADRs 0001–0008, configuration specification, service provider that merges and publishes the configuration.
- Configuration validation (ADR-0007): profiles, options and `html.*` are checked when built; errors are an `InvalidConfigurationException` naming the full key (`html-translator.profiles.docs.term_policy: expected one of …`), suggest the closest key or value for typos and never quote secrets.
- `LaravelPsr18Client`: model calls go through Laravel's HTTP client (ADR-0004, accepted), so `Http::fake()`, Telescope and Laravel's HTTP events see them; connection failures become a PSR-18 `NetworkException` with credentials redacted.
- Provider drivers: `openai`, `gemini`, `ollama`, `vllm`, `lm_studio`, `openai_compatible`, `anthropic` and `pseudo` entries build the core providers; missing keys name the env variable to set, `http.retry` maps to the core retry policy. `laravel_ai` is reserved for 0.3.
- `HtmlTranslation` facade and `HtmlTranslationManager` (also injectable as `Contracts\TranslatesHtml`): `translate($html, 'de')`, the immutable `PendingTranslation` (`provider()`, `profile()`, `from()`, `fallback()`, `maxCorrectiveRetries()`, `batchSize()`, `tokenBudget()`, `onProgress()`, `withOptions()`) and `translator()` for the core translator, memoized per provider.
- Cache through a Laravel cache store (`cache.*`, ADR-0005) and logging to a Laravel log channel (`log_channel`); the HTTP client, PSR-17 factories, cache pool and logger can be replaced by binding `HtmlTranslatorServiceProvider::HTTP_CLIENT`, `REQUEST_FACTORY`, `STREAM_FACTORY`, `CACHE` and `LOGGER`.
- `pseudo` provider options `corrupt_every` and `corrupt_retries` for testing fallbacks without a model.
- `HtmlTranslation::fake()` for application tests: no network or configuration, pseudo-localized or canned results (`fake(['de' => fn ($html) => …])`), `failWith()` for error handling, `recorded()` and the assertions `assertTranslated()`, `assertTranslatedTo()`, `assertNotTranslated()`, `assertTranslatedTimes()`, `assertNothingTranslated()`. The facade now resolves `Contracts\TranslatesHtml`; inject the contract to stay fakeable.
- `php artisan html-translator:translate page.html --to=de --to=fr` (file or `-` for STDIN; `--from`, `--provider`, `--profile`, `--fallback`, `--output` with `{locale}`): HTML to STDOUT or files, progress and a summary per locale on STDERR, exit code 1 when a result is incomplete.
- `php artisan html-translator:check [--provider=…] [--ping]`: lists every configuration problem of the settings, providers, profiles and options in one run, without secrets.
- An "Html Translator" section in `php artisan about`: versions, default provider, driver, model, cache store and log channel.
- README with tested examples (every runnable snippet runs in the test suite), Laravel Boost guidelines and integration tests against the real APIs (`composer test:integration`).

[Unreleased]: https://github.com/mtubis/html-translator-laravel/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/mtubis/html-translator-laravel/releases/tag/v0.2.2
[0.2.1]: https://github.com/mtubis/html-translator-laravel/releases/tag/v0.2.1
[0.2.0]: https://github.com/mtubis/html-translator-laravel/releases/tag/v0.2.0
[0.1.0]: https://github.com/mtubis/html-translator-laravel/releases/tag/v0.1.0
