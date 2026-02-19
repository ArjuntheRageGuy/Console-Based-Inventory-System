import 'dart:io';

class Product {
  String name;
  double price;
  int quantity;

  Product({
    this.name = '',
    this.price = 0.0,
    this.quantity = 0,
  });
}

class InventorySystem {
  List<Product> products = [];

  void addProduct() {
    stdout.write('Enter product name: ');
    String? name = stdin.readLineSync();
    
    if (name == null || name.isEmpty) {
      print('Invalid product name!');
      return;
    }

    stdout.write('Enter Price: ');
    double? price;
    try {
      price = double.parse(stdin.readLineSync() ?? '0');
      if (price <= 0) {
        print('Price must be greater than 0!');
        return;
      }
    } catch (e) {
      print('Invalid price entered!');
      return;
    }

    stdout.write('Enter Quantity: ');
    int? quantity;
    try {
      quantity = int.parse(stdin.readLineSync() ?? '0');
      if (quantity <= 0) {
        print('Quantity must be greater than 0!');
        return;
      }
    } catch (e) {
      print('Invalid quantity entered!');
      return;
    }

    products.add(Product(name: name, price: price, quantity: quantity));
    print('Product Added Successfully.\n');
  }

  void viewProducts() {
  if (products.isEmpty) {
    print('No products in inventory!\n');
    return;
  }

  // Column widths
  const nameWidth = 20;
  const priceWidth = 12;
  const qtyWidth = 10;
  const amountWidth = 12;

  double totalSales = 0;

  print('=========================================================');
  print('\t\tInventory System');
  print('=========================================================');
  print('${'Product'.padRight(nameWidth)}'
      '${'Price'.padRight(priceWidth)}'
      '${'Quantity'.padRight(qtyWidth)}'
      '${'Amount'.padRight(amountWidth)}');
  print('-' * (nameWidth + priceWidth + qtyWidth + amountWidth));

  for (var product in products) {
    double amount = product.price * product.quantity;
    totalSales += amount;

    print('${product.name.padRight(nameWidth)}'
        '${product.price.toStringAsFixed(2).padRight(priceWidth)}'
        '${product.quantity.toString().padRight(qtyWidth)}'
        '${amount.toStringAsFixed(2).padRight(amountWidth)}');
  }

  print('\t\t\t\t-------------------------');
  print('\t\t\t\tTotal Sales:\t${totalSales.toStringAsFixed(2)}');
  print('');
}

  void sellProduct() {
    if (products.isEmpty) {
      print('No products in inventory!\n');
      return;
    }

    stdout.write('Enter product name to sell: ');
    String? productName = stdin.readLineSync();

    if (productName == null || productName.isEmpty) {
      print('Invalid product name!\n');
      return;
    }

    Product? product;
    for (var p in products) {
      if (p.name.toLowerCase() == productName.toLowerCase()) {
        product = p;
        break;
      }
    }

    if (product == null) {
      print('Product not found!\n');
      return;
    }

    stdout.write('Enter quantity to sell: ');
    int? quantityToSell;
    try {
      quantityToSell = int.parse(stdin.readLineSync() ?? '0');
      if (quantityToSell <= 0) {
        print('Quantity must be greater than 0!\n');
        return;
      }
    } catch (e) {
      print('Invalid quantity entered!\n');
      return;
    }

    if (quantityToSell > product.quantity) {
      print('Insufficient stock! Available: ${product.quantity}\n');
      return;
    }

    product.quantity -= quantityToSell;
    print('Sale completed successfully! Remaining stock: ${product.quantity}\n');
  }

  void displayMenu() {
    print('\n1. Add Product');
    print('2. View Products');
    print('3. Sell Product');
    print('4. Exit');
    stdout.write('\nEnter Choice: ');
  }

  void run() {
    while (true) {
      displayMenu();
      String? choice = stdin.readLineSync();

      switch (choice) {
        case '1':
          addProduct();
          break;
        case '2':
          viewProducts();
          break;
        case '3':
          sellProduct();
          break;
        case '4':
          print('Thank you for using Inventory System. Goodbye!');
          return;
        default:
          print('Invalid choice! Please enter 1-4.\n');
      }
    }
  }
}

void main() {
  print('========================================');
  print('    Console-Based Inventory System     ');
  print('========================================');
  
  InventorySystem system = InventorySystem();
  system.run();
}
