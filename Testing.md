# Tipo de pruebas

## Functional
Una prueba funcional es una prueba basada en la ejecución, revisión y retroalimentación de las funcionalidades previamente diseñadas para el software (requisitos funcionales)

### Unit testing
Se encarga de testear de forma individual los módulos o componentes de una aplicación, estos test son escritos por el desarrollador de dicho modulo/componente luego de haberse creado el mismo. Cada función del modulo es probada por unit test en especifico (escrito en el mismo lenguaje que el modulo). Además de verificar que el código hace lo que tiene que hacer, verificamos que sea correcto el nombre, los nombres y tipos de los parámetros, el tipo de lo que se devuelve, que si el estado inicial es válido, entonces el estado final es válido también.

**Ejemplo:**
```js
// Jest
function sum(a, b) {
  return a + b;
}

test('la suma de 1 + 2 es igual a 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```
> ✓ la suma de 1 + 2 es igual a 3 (5ms)


### Integration testing
### System testing
### Acceptance testing

## No-Functional
Una prueba no funcional es una prueba cuyo objetivo es la verificación de un requisito que especifica criterios que pueden usarse para juzgar la operación de un sistema (requisitos no funcionales) como por ejemplo la disponibilidad, accesibilidad, usabilidad, mantenibilidad, seguridad, rendimiento.

### Performance testing
### Security testing
### Usability testing
### Compatibility testing