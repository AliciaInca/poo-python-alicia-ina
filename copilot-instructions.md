# AI Coding Guidelines for POO Python Project

## Architecture Overview
This is a Python OOP demonstration project with a simple layered architecture:
- `modelos/`: Contains domain classes (Persona, Estudiante) implementing inheritance and polymorphism
- `servicios/`: Contains service classes (GestorPersonas) for managing domain objects
- `main.py`: Entry point demonstrating usage

## Key Patterns
### Encapsulation
Use private attributes with double underscores (`__`) and provide getter methods:
```python
class Persona:
    def __init__(self, nombre, edad):
        self.__nombre = nombre  # Private attribute
        self.__edad = edad

    def get_nombre(self):  # Getter method
        return self.__nombre
```

### Inheritance and Polymorphism
- Base classes in `modelos/persona.py` define common behavior
- Derived classes like `Estudiante` extend base classes and override methods
- Use `super().__init__()` for proper inheritance initialization
- Polymorphic methods like `mostrar_informacion()` are overridden in subclasses

### Service Layer Pattern
- Services in `servicios/` manage collections of domain objects
- Example: `GestorPersonas` maintains a list and provides CRUD-like operations
- Services call polymorphic methods on domain objects for consistent behavior

## Naming Conventions
- Use Spanish for class names, attributes, and comments (e.g., `Persona`, `nombre`, `edad`)
- Method names follow snake_case (e.g., `get_nombre`, `mostrar_informacion`)
- Private attributes prefixed with `__`

## Development Workflow
- Run the application: `python main.py`
- No build system or tests currently implemented
- Direct execution demonstrates OOP concepts through console output

## Code Organization
- Import statements at top of files
- One class per file in `modelos/`
- Service classes handle business logic separate from data models
- Main script creates instances and demonstrates interactions

## Common Patterns
- Constructor initialization with required parameters
- Method overriding for specialized behavior in subclasses
- List-based storage in services for simplicity
- Print-based output for demonstration purposes