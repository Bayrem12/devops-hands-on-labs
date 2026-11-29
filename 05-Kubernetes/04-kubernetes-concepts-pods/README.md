# YAML Introduction

YAML (YAML Ain't Markup Language) is a human-readable data serialization format commonly used for configuration files.

In Kubernetes, YAML is used to define resources and describe their desired configuration.

## 1. Key-Value Pairs

YAML uses key-value pairs to represent data.

### Syntax

```yaml
Key: Value
```

### Example

```yaml
Fruit: Apple
Vegetable: Carrot
Liquid: Water
Meat: Chicken
```

**Remember:** Always include a space after the colon separating a key from its value.

## 2. Arrays / Lists

A list stores multiple items under one key.

Each item starts with a dash (`-`).

### Example

```yaml
Fruits:
  - Orange
  - Apple
  - Banana

Vegetables:
  - Carrot
  - Cauliflower
  - Tomato
```

**Remember:**
- Use `-` to define list items.
- List items maintain their order.
- Items belonging to the same list must have consistent indentation.

## 3. Dictionaries / Maps

A dictionary (also called a map) groups related properties under one key.

### Example

```yaml
Banana:
  Calories: 105
  Fat: 0.4 g
  Carbs: 27 g

Grapes:
  Calories: 62
  Fat: 0.3 g
  Carbs: 16 g
```

**Remember:**
- A dictionary contains key-value pairs.
- Properties belonging to the same dictionary must have consistent indentation.
- Dictionary property order does not affect the meaning of the data.

## 4. Nested Structures

YAML allows dictionaries and lists to be combined.

For example, a list can contain dictionaries.

### Example

```yaml
Fruits:
  - Banana:
      Calories: 105
      Fat: 0.4 g
      Carbs: 27 g

  - Grape:
      Calories: 62
      Fat: 0.3 g
      Carbs: 16 g
```

This structure represents a list of fruits, where each item contains additional properties.

## 5. Lists of Dictionaries

When representing multiple objects with several properties, use a list of dictionaries.

### Example

```yaml
- Color: Blue
  Model:
    Name: Corvette
    Year: 1995
  Transmission: Manual
  Price: $20,000

- Color: Grey
  Model:
    Name: Corvette
    Year: 1995
  Transmission: Manual
  Price: $22,000

- Color: Red
  Model:
    Name: Corvette
    Year: 1995
  Transmission: Automatic
  Price: $20,000
```

Each list item represents a car with its own properties.

## 6. YAML Indentation

Indentation defines the relationships between YAML elements.

Incorrect indentation can change the structure of the data or cause parsing errors.

### Correct Example

```yaml
Banana:
  Calories: 105
  Fat: 0.4 g
  Carbs: 27 g
```

### Incorrect Example

```yaml
Banana:
  Calories: 105
    Fat: 0.4 g
    Carbs: 27 g
```

The properties are incorrectly indented.

**Best Practices:**
- Use spaces instead of tabs.
- Keep indentation consistent.
- Align properties at the same nesting level.
- Two spaces per indentation level is a common convention.

## 7. YAML Comments

Comments help explain configuration files.

Any line beginning with `#` is treated as a comment.

### Example

```yaml
# Application configuration
App:
  Name: MyApplication
  Environment: Production
```

Comments are ignored by the YAML parser.

## 8. YAML Data Structures – Quick Reference

| Structure | Purpose | Example |
|---|---|---|
| Key-value pair | Store a value | `Fruit: Apple` |
| List / Array | Store ordered items | `Fruits: - Apple` |
| Dictionary / Map | Group related properties | `Banana: Calories: 105` |
| Nested structure | Combine data structures | List containing dictionaries |
| Comment | Add explanations | `# Configuration` |

## 9. Important Things to Remember

- YAML is designed to be human-readable.
- Key-value pairs use a colon followed by a space.
- Lists use a dash (`-`) for each item.
- Dictionaries group related properties.
- Lists are ordered; dictionary property order is not significant.
- Nested structures combine lists and dictionaries.
- Indentation defines the data hierarchy.
- Use spaces, not tabs.
- Comments begin with `#`.

## 10. Connection to Kubernetes

Kubernetes uses YAML manifests to describe resources such as Pods, Deployments, and Services.

The YAML fundamentals learned here will help us understand and write Kubernetes manifests in the next lessons.
