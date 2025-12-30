# Cron Expression Parser

A CLI tool to parse and expand cron expressions. Takes a standard cron string and shows you exactly when it'll run by expanding each field.

Built this as a take-home exercise - wanted to keep it simple but production-ready. No external cron libraries used, everything's custom.

## Quick Start

```bash
npm install
npm start "*/15 0 1,15 * 1-5 /usr/bin/find"
```

That's it. You'll get a table showing all the expanded values for each field.

## What It Does

Parses the standard 5-field cron format:
- Minute (0-59)
- Hour (0-23)  
- Day of month (1-31)
- Month (1-12)
- Day of week (0-6, where 0 = Sunday)

Plus the command that runs.

Supports all the usual cron syntax:
- `*` - every value
- `*/15` - every 15 units (step values)
- `1-5` - range from 1 to 5
- `1,5,10` - specific values
- Mix and match: `1-10/2,15` works too

## Example

Input:
```
*/15 0 1,15 * 1-5 /usr/bin/find
```

Output:
```
minute          0 15 30 45
hour            0
day of month    1 15
month           1 2 3 4 5 6 7 8 9 10 11 12
day of week     1 2 3 4 5
command         /usr/bin/find
```

## Installation

```bash
npm install
```

Requires Node.js 18+. That's it.

## Usage

```bash
npm start "YOUR_CRON_EXPRESSION"
```

Or directly:
```bash
npx ts-node src/main.ts "*/15 0 * * * /usr/bin/backup"
```

## Testing

```bash
npm test
```

Coverage is decent - around 80%+. Tests cover the main parsing logic, edge cases, and error handling. Run with coverage if you want details:

```bash
npm run test:coverage
```

## Project Structure

```
src/
├── main.ts              # CLI entry point
├── cron/
│   ├── cron.service.ts  # Main orchestrator - splits input and coordinates parsing
│   ├── cron.interface.ts
│   └── field/
│       ├── field.parser.ts      # Core parsing logic - handles *, */n, ranges, lists
│       └── field.defination.ts  # Field constraints (min/max for each field)
├── formatter/
│   └── table.formatter.ts       # Formats output into that nice table
└── tests/                       # Jest tests
```

## Design Decisions

Kept it simple. Three main classes:
- `CronService` - splits the input string, coordinates parsing
- `CronFieldsParser` - does the heavy lifting parsing individual fields
- `TableFormatter` - makes it pretty

Used a Set to handle duplicates naturally (like `1,5,1` becomes `[1,5]`). Learned this pattern from working with large datasets - Set is O(1) for adds and automatically dedupes. Validation happens at parse time - fail fast with clear errors.

## Error Handling

Tries to give helpful error messages. If you pass something invalid, it'll tell you what's wrong:

```
Error while parsing the cron input: Value 70 is out of range [0, 59]
```

## Building

```bash
npm run build
```

Compiles to `dist/`. Not strictly necessary since we're using ts-node, but useful if you want to ship it.

## Limitations

- Standard 5-field format only (no seconds, no years)
- No special strings like `@yearly` or `@monthly`
- Doesn't validate day-of-month against specific months (Feb 30 won't be caught)

These are intentional - kept scope focused on the core parsing logic.

## Tech Stack

- TypeScript (strict mode)
- Jest for testing
- ts-node for running


