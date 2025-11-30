# OOP Coffee Machine

A Python-based coffee machine simulator built using Object-Oriented Programming principles. This project demonstrates OOP concepts including classes, encapsulation, and separation of concerns.

## Features

- **Multiple Coffee Options**: Choose from espresso, latte, or cappuccino
- **Resource Management**: Tracks water, milk, and coffee levels
- **Payment Processing**: Accepts coins (quarters, dimes, nickels, pennies) and calculates change
- **Resource Reports**: Check current resource levels and profit
- **Input Validation**: Ensures sufficient resources and payment before making coffee

## Project Structure

```
OOP_Coffee_Machine/
├── Main_OOP_coffee_machine.py    # Main entry point and program loop
├── Coffee_Maker_Menu.py           # Menu and MenuItem classes
├── coffee_maker_resources.py      # CoffeeMaker class (resource management)
├── Coffee_money_machine.py        # MoneyMachine class (payment processing)
└── coffee_machine.py              # Legacy procedural version (reference)
```

## Classes

### MenuItem
Located in `Coffee_Maker_Menu.py`

Represents a single menu item (drink):
- **Attributes**:
  - `name`: Name of the drink
  - `cost`: Price of the drink
  - `ingredients`: Dictionary containing water, milk, and coffee amounts

### Menu
Located in `Coffee_Maker_Menu.py`

Manages the available drinks menu:
- **Methods**:
  - `get_items()`: Returns a formatted string of all available menu items
  - `find_drink(order_name)`: Searches for a drink by name and returns the MenuItem if found

### CoffeeMaker
Located in `coffee_maker_resources.py`

Manages coffee machine resources and operations:
- **Resources**: Tracks water (ml), milk (ml), and coffee (g)
- **Methods**:
  - `report()`: Displays current resource levels
  - `is_resource_sufficient(drink)`: Checks if there are enough ingredients
  - `make_coffee(order)`: Deducts ingredients and prepares the drink

### MoneyMachine
Located in `Coffee_money_machine.py`

Handles all payment-related operations:
- **Currency**: Uses USD ($)
- **Coin Values**: Quarters ($0.25), Dimes ($0.10), Nickels ($0.05), Pennies ($0.01)
- **Methods**:
  - `report()`: Displays current profit
  - `process_coins()`: Calculates total from inserted coins
  - `make_payment(cost)`: Processes payment and returns change if applicable

## Menu Items

| Drink      | Water (ml) | Milk (ml) | Coffee (g) | Cost ($) |
|------------|------------|-----------|------------|----------|
| Espresso   | 50         | 0         | 18         | 1.50     |
| Latte      | 200        | 150       | 24         | 2.50     |
| Cappuccino | 250        | 50        | 24         | 3.00     |

## Usage

### Running the Program

```bash
python Main_OOP_coffee_machine.py
```

**Note**: Ensure that `Coffee_Maker_Menu.py` is accessible as `menu.py` (either rename the file or update the import statement in `Main_OOP_coffee_machine.py`).

### Commands

- **Select a drink**: Type `espresso`, `latte`, or `cappuccino`
- **View report**: Type `report` to see resource levels and profit
- **Turn off**: Type `off` to exit the program

### Example Session

```
What would you like? (latte/espresso/cappuccino/): latte
Please insert coins.
How many quarters?: 10
How many dimes?: 0
How many nickles?: 0
How many pennies?: 0
Here is $0.0 in change.
Here is your latte ☕️. Enjoy!

What would you like? (latte/espresso/cappuccino/): report
Water: 100ml
Milk: 50ml
Coffee: 76g
Money: $2.5

What would you like? (latte/espresso/cappuccino/): off
```

## Requirements

- Python 3.x
- All project files in the same directory

## OOP Design Principles

This project demonstrates:

1. **Encapsulation**: Each class manages its own data and operations
2. **Separation of Concerns**: 
   - `Menu` and `MenuItem` handle menu structure
   - `CoffeeMaker` handles resource management
   - `MoneyMachine` handles financial transactions
   - Main file orchestrates the interaction
3. **Reusability**: Classes can be easily extended or modified independently
4. **Single Responsibility**: Each class has a focused, well-defined purpose

## Notes

- The machine starts with 300ml water, 200ml milk, and 100g coffee
- Resources are automatically deducted when a drink is made
- Insufficient resources or payment will prevent the order from being processed
- Change is automatically calculated and returned when overpayment occurs
- Invalid menu selections are handled gracefully with an error message

## Future Enhancements

Potential improvements:
- Add more drink options
- Implement resource refilling functionality
- Add transaction history
- Create a GUI version
- Add inventory management features
- Support for different currencies
- Admin mode for maintenance and configuration
