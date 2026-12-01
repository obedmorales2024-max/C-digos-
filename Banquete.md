
import 'dart:io';


void main() {
  // Se solicita el número de personas al usuario (NP)
  stdout.write('Ingrese el número de personas que se atenderán (NP): ');
  String? input = stdin.readLineSync();

  // Validar que la entrada no sea nula o vacía y convertirla a entero
  if (input != null && int.tryParse(input) != null) {
    int np = int.parse(input);
    double tot = 0.0;

    // Se compara si el número de personas es mayor a 300
    if (np > 300) {
      tot = np * 75.00;
    } 
    // Se compara si el número de personas es mayor a 200
    else if (np > 200) {
      tot = np * 85.00;
    } 
    // Si es 200 o menos
    else {
      tot = np * 95.00;
    }

    // Se imprime el total que se va a pagar por el banquete (TOT)
    print('El total que se va a pagar por el banquete es: \$${tot.toStringAsFixed(2)}');
  } else {
    print('Por favor, ingrese un número entero válido.');
  }
}