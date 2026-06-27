# Caso: sistema de empleados

Una empresa tiene diferentes tipos de empleados:
- Empleados administrativos
- Empleados de ventas
- Empleados de soporte

Todos los empleados tienen:
- Código
- Nombre
- Salario

Además, cada tipo de empleado tiene características específicas:
- Empleados administrativos: bono por desempeño
- Empleados de ventas: comisión por ventas
- Empleados de soporte: horas extras trabajadas

```plantuml
@startuml

class Employee {
    - id: String
    - name: String
    - salary: double

    + showInformation(): void
    + calculateSalary(): double
}

class AdministrativeEmployee {
    - bonus: double
}

class SalesEmployee {
    - commission: double
}

class SupportEmployee {
    - overtimeHours: int
}

Employee <|-- AdministrativeEmployee
Employee <|-- SalesEmployee
Employee <|-- SupportEmployee

@enduml
```