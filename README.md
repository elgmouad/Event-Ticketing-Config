# Event-Ticketing-Config

Centralized configuration of the [Event Ticketing Platform](https://github.com/elgmouad/Event-Ticketing), served by `config-service` (Spring Cloud Config Server).

## Files

| File | Applies to |
|---|---|
| `application.yml` | All client services |
| `<service-name>.yml` | One service only. Added when a service needs its own settings |

A value in `<service-name>.yml` overrides the same value in `application.yml`.

## Check the Served Configuration

With `config-service` running, open:

```text
http://localhost:8888/auth-service/default
```

The response lists the configuration files that apply to `auth-service`.

## Rules

- **No secrets.** Passwords, tokens and private keys are injected at deployment time and are never stored here.
- Services read the `main` branch.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/).
