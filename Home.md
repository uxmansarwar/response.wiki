# uxmansarwar/response Package Documentation

## Introduction

Welcome to the **uxmansarwar/response** PHP package by **Uxman Sarwar** a ***Sr. PHP Developer***.

This package provides a structured approach to handling API responses in PHP applications. It simplifies response management by offering dynamic result storage, error handling, and user input retrieval in JSON and array formats.

### Developer Info
- **Author:** Uxman Sarwar  
- **GitHub:** [[github.com/uxmansarwar](https://github.com/uxmansarwar)](https://github.com/uxmansarwar)  
- **LinkedIn:** [[linkedin.com/in/uxmansarwar](https://www.linkedin.com/in/uxmansarwar)](https://www.linkedin.com/in/uxmansarwar)  
- **Email:** [[uxmansrwr@gmail.com](mailto:uxmansrwr@gmail.com)](mailto:uxmansrwr@gmail.com)  

---

## Features

- Efficient response management with a singleton-based approach.
- Dynamic storage for results and errors.
- Automatic capturing of `$_GET`, `$_POST`, and JSON payloads.
- Supports JSON, array, and custom key-value output formats.
- Compatible with PHP 7.2 and above.

---

## Installation

Install via Composer:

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
$responseArray = Response::collection();
```

### 6. Include User Input in Response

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

The `Response` class implements the Singleton pattern, ensuring a single instance is used throughout your application:

```php
$instance = Response::init();
```

### Using Collection Method

Retrieve response data as an associative array:

```php
$response = Response::collection();
```

---

## Testing

This package supports automated testing with **PHPStan**, **PHP-CS-Fixer**, and **PestPHP**.

### Install Development Dependencies

```bash
composer install --dev
```

### Run PHPStan Static Analysis

```bash
vendor/bin/phpstan analyse
```

### Run PestPHP Tests

```bash
vendor/bin/pest
```

### Run PHP-CS-Fixer to Ensure Code Formatting

```bash
vendor/bin/php-cs-fixer fix
```

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'feat: Add new feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Create a new Pull Request

---

## License

This project is open-source and available under the [[MIT License](https://github.com/uxmansarwar/response/blob/master/LICENSE)](https://github.com/uxmansarwar/response/blob/master/LICENSE).

---

## Contact

- **Email:** [[uxmansrwr@gmail.com](mailto:uxmansrwr@gmail.com)](mailto:uxmansrwr@gmail.com)  
- **GitHub:** [[Uxman Sarwar](https://github.com/uxmansarwar)](https://github.com/uxmansarwar)  
- **LinkedIn:** [[Uxman Sarwar](https://www.linkedin.com/in/uxmansarwar)](https://www.linkedin.com/in/uxmansarwar)  

Thank you for using the **Response** package! 🚀