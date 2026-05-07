# Jest Testing Guide

This project uses **Jest** as the testing framework for validating application functionality. Jest is a zero-config JavaScript testing framework with excellent support for Node.js and Express applications.

## Overview

- **Testing Framework**: Jest
- **HTTP Testing**: Supertest (for Express.js endpoint testing)
- **Application**: Express.js server
- **Test Location**: `__tests__/` directory

## Installation

All dependencies are already configured. Install them with:

```bash
npm install
```

## Running Tests

### Run all tests
```bash
npm test
```

### Run tests in watch mode (re-run on file changes)
```bash
npm test -- --watch
```

### Run tests with coverage report
```bash
npm test -- --coverage
```

### Run specific test file
```bash
npm test app.test.js
```

## Project Structure

```
jest-project/
├── server.js          # Main Express server
├── src/
│   └── app.js        # Application logic
├── __tests__/
│   └── app.test.js   # Test suite
├── package.json
└── README.md
```

## Test Setup

Tests are located in the `__tests__/` directory. Jest automatically discovers and runs files matching these patterns:
- `**/__tests__/**/*.js`
- `**/*.test.js`
- `**/*.spec.js`

## Example Test Structure

```javascript
// __tests__/app.test.js
const app = require('../src/app');
const request = require('supertest');

describe('App', () => {
  test('should return hello message', async () => {
    const response = await request(app)
      .get('/api/hello')
      .expect(200);
    
    expect(response.body.message).toBe('Hello World');
  });
});
```

## Available NPM Scripts

| Script | Description |
|--------|-------------|
| `npm test` | Run all tests with Jest |
| `npm start` | Start the server in production mode |
| `npm run dev` | Start the server with nodemon (auto-reload) |

## Testing Best Practices

1. **Organize tests** - Keep tests in `__tests__/` directory
2. **Use descriptive names** - Test names should clearly describe what is being tested
3. **Use `describe` blocks** - Group related tests together
4. **Keep tests isolated** - Each test should be independent
5. **Mock external dependencies** - Mock API calls, databases, etc.
6. **Use Supertest for HTTP testing** - For testing Express endpoints

## Common Assertion Examples

```javascript
// Equality
expect(value).toBe(expected);
expect(value).toEqual(expected);

// Truthy/Falsy
expect(value).toBeTruthy();
expect(value).toBeFalsy();

// Arrays
expect(array).toContain(item);
expect(array).toHaveLength(3);

// Exceptions
expect(() => functionThatThrows()).toThrow();

// Async/Promises
await expect(promise).resolves.toEqual(value);
```

## Supertest for Express Testing

Supertest allows you to test HTTP endpoints easily:

```javascript
const request = require('supertest');
const app = require('../src/app');

test('GET /api/users should return user list', async () => {
  const response = await request(app)
    .get('/api/users')
    .expect(200)
    .expect('Content-Type', /json/);
  
  expect(response.body).toBeInstanceOf(Array);
});

test('POST /api/users should create a user', async () => {
  const response = await request(app)
    .post('/api/users')
    .send({ name: 'John' })
    .expect(201);
  
  expect(response.body.id).toBeDefined();
});
```

## Debugging Tests

### Run tests with verbose output
```bash
npm test -- --verbose
```

### Debug specific test
```bash
node --inspect-brk node_modules/.bin/jest --runInBand
```

Then open `chrome://inspect` in Chrome DevTools.

## Additional Resources

- [Jest Documentation](https://jestjs.io/)
- [Supertest GitHub](https://github.com/visionmedia/supertest)
- [Express Testing Guide](https://expressjs.com/en/guide/testing.html)

## Contributing

When adding new features:
1. Write tests first (TDD approach)
2. Ensure all tests pass: `npm test`
3. Check coverage: `npm test -- --coverage`
4. Commit with passing tests

---

**Last Updated**: 2026-05-06
