Welcome to the RobertUN wiki!
The main goal of this wiki is to show the road and challenges to develop an exploration rover at the Universidad Nacional de Colombia - Sede Medellín.

# Alguna información para tener en cuenta.
Este proyecto esta subdividido en multiples subproyectos relacionados con el equipo: 
* Control de potencia
* Diseño mecánico
* Visión artificial
* Brazo robótico
* Sensores ambientales
* Control y sensado de corriente

Debido a esto, cada subproyecto tiene su propia carpeta dentro del reposiotrio, de forma que dentro del repo se tenga toda la información y la evolución de los diferentes elementos que lo componen.
```
  RobertUN/  
    │  
    ├── Sistema_Potencia/  
    │   ├── Arduino/  
    │   │   └── <programa>.ino  
    │   └── C/  
    │       └── program.c  
    │  
    ├── Arm_Devel/  
    │   ├── STEP_files/  
    │   │   └── <file_X>.step  
    │   └── python/  
    │   │   └── logic.py  
    │   │   └── model_arm.py  
    │   └── java/  
    │       └── service.java  
    │  
    ├── Mechanical_Design/  
    │   ├── STEP_files/  
    │   │   └── <file_X>.step 
    │   └── images/  
    │       └── <pieza>.jpeg  
    │   └── blueprints/  
    │       └── <pieza>.pdf  
    │  
    ├── feature-B/  
    │   ├── javascript/  
    │   │   └── ui.js  
    │   └── go/  
    │       └── api.go  
    └── README.md  
```