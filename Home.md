# uxmansarwar/response Package Documentation

## Introduction

Welcome to the **uxmansarwar/response** PHP package by **Uxman Sarwar**.

This package helps you handle API responses efficiently in PHP applications. It simplifies how results, errors, and user inputs are returned in your responses.

### Developer Info
- **Author:** Uxman Sarwar  
- **GitHub:** [[github.com/uxmansarwar](https://github.com/uxmansarwar)]
- **LinkedIn:** [[linkedin.com/in/uxmansarwar](https://www.linkedin.com/in/uxmansarwar)]
- **Email:** [uxmansrwr@gmail.com] 

---

## Features

- Easy response handling
- Support for results, errors, and user inputs
- JSON and array output formats
- Uses Singleton pattern for a single instance

---

## Installation

You can add this package to your PHP project using Composer:

```bash
composer require uxmansarwar/response
```

---

## Basic Usage

### 1. Initialize the Package

```php
use UxmanSarwar\Response;

Response::init();
```

### 2. Add a Result

```php
Response::result('Data processed successfully');
```

### 3. Add an Error

```php
Response::error('Something went wrong');
```

### 4. Return a JSON Response

```php
echo Response::json();
```
**Output:**
```json
{
  "result": [
    "Data processed successfully"
  ],
  "error": [
    "Something went wrong"
  ]
}
```

### 5. Return Response as Array

```php
$responseArray = Response::array();
```

### 6. Including User Input in Response

```php
Response::input(true);
echo Response::json();
```
**Output:**
```json
{
  "result": [],
  "error": [],
  "input": {
    "key1": "value1",
    "key2": "value2"
  }
}
```

### 7. Using Custom Keys for Results and Errors

```php
Response::key('user')->result('User created successfully');
Response::key('user')->error('Email already exists');
```
**Output:**
```json
{
  "result": {
    "user": [
      "User created successfully"
    ]
  },
  "error": {
    "user": [
      "Email already exists"
    ]
  }
}
```

---

## Advanced Usage

### Initializing with User Input

The package automatically merges `$_GET`, `$_POST`, and raw JSON input from `php://input`. You can retrieve all user inputs by enabling input return:

```php
Response::input(true);
```

### Singleton Pattern

The `Response` class uses a Singleton pattern, which means only one instance is used throughout your application:

```php
$instance = Response::init();
```

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Create a new Pull Request

---

## License

This project is open-source and available under the [[MIT License](https://github.com/uxmansarwar/response/blob/master/LICENSE)].

---

## Contact

- **Email:** [uxmansrwr@gmail.com]
- **GitHub:** [[Uxman Sarwar](https://github.com/uxmansarwar)]
- **LinkedIn:** [[Uxman Sarwar](https://www.linkedin.com/in/uxmansarwar)]

Thank you for using the **Response** package! 🚀
