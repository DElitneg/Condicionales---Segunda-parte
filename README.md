# Condicionales---Segunda-parte

// 11.El triangulo de lados:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Medidas del primer lado del triangulo");
            int primerLado;
            primerLado = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Medidas del segundo lado del triangulo");
            int segundoLado;
            segundoLado = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Medidas del tercer lado del triangulo");
            int tercerLado;
            tercerLado = Convert.ToInt32(Console.ReadLine());

            if(primerLado == segundoLado)
            {

                if(segundoLado == tercerLado)
                {
                    Console.WriteLine("El triangulo es Equilátero");
                }
                else if (segundoLado != tercerLado)
                {
                    Console.WriteLine("El triangulo es Isóceles");
                }

            }
            else if(segundoLado == tercerLado)
            {
                Console.WriteLine("El triángulo es Isóceles");
            }
            else if (primerLado == tercerLado)
            {
                Console.WriteLine("El triángulo es Isóceles");
            }


            else if(primerLado != segundoLado)
            {
                if(segundoLado != tercerLado)
                {
                    Console.WriteLine("El triángulo es Escaleno");
                }
                
            }
        

        }
    }
}


// 2. Calculadora de IMC:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Peso");
            Double peso;
            peso = Convert.ToDouble(Console.ReadLine());

            Console.WriteLine("Altura");
            Double altura;
            altura = Convert.ToDouble(Console.ReadLine());

            Double IMC;
            IMC = peso / (altura * altura);
            
            if(IMC > 25)
            {
                Console.WriteLine("Adelgaza gordo obeso");
            }

            else
            {
                Console.WriteLine("Rango normal (" + IMC + ")");
            }


        }
    }
}


// 3. Jubilación Anticipada:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Gender: ( M / F )");
            Console.WriteLine("Press -1- for Male");
            Console.WriteLine("Press -2- for Female");

            int genero;
            genero = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Edad:");
            int edad;
            edad = Convert.ToInt32(Console.ReadLine());


            if (genero == 1)
            {
                if (edad >= 65)
                {
                    Console.WriteLine("Puede iniciar el trámite jubilatorio");
                }
                else
                {
                    Console.WriteLine("No puedes empezar el plan juvilatorio");
                }

            }
            else if (genero == 2)
            {
                if (edad >= 60)
                {
                    Console.WriteLine("Puede iniciar el trámite jubilatorio");
                }

                else
                {
                    Console.WriteLine("No puedes empezar el plan juvilatorio");
                }

            }



        }
    }
}

// 4. Aumento Salarial:


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Sueldo:");
            int sueldo;
            sueldo = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Años de antiguedad:");
            int añosAntiguedad;
            añosAntiguedad = Convert.ToInt32(Console.ReadLine());

            int aumentoVeinte;
            aumentoVeinte = (sueldo / 100) * 20;

            int aumentoCinco;
            aumentoCinco = (sueldo / 100) * 5;

            int aumentoTotalJoven;
            aumentoTotalJoven = sueldo + aumentoCinco;

            int aumentoTotalViejo;
            aumentoTotalViejo = sueldo + aumentoVeinte;

            if(añosAntiguedad >= 10)
            {
                Console.WriteLine("Aumento de sueldo del 20%: " + aumentoTotalViejo);
            }
            else if(añosAntiguedad < 10)
            {
                Console.WriteLine("Aumento de sueldo del 5%: " + aumentoTotalJoven);
            }


        }
    }
}


// 5. Conversor de Segundos:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Segundos:");
            int segundos;
            segundos = Convert.ToInt32(Console.ReadLine());

            int minutos;
            minutos = segundos / 60;


            int diferencia;
            diferencia = segundos - minutos*60; 

       
            if(segundos<=60)
            {
                Console.WriteLine(segundos + " Segundos ");
            }

            else if(segundos>60)
            {
                Console.WriteLine(minutos + " Minutos y " + diferencia + " Segundos");
            }



        }
    }
}


// 6. Sistema de Becas:


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Promedio:");
            int promedio;
            promedio = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Kilometros de distancia de la casa a la facultad:");
            int kms;
            kms = Convert.ToInt32(Console.ReadLine());

            if(promedio > 8 || kms > 50)
            {
                Console.WriteLine("Beca concedida");
            }
            else
            {
                Console.WriteLine("Beca rechazada");
            }
          


        }
    }
}

// 7. Cajero Automático:


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Saldo actual:");
            int saldo;
            saldo = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Cuanto dinero desea retirar?");
            int retiro;
            retiro = Convert.ToInt32(Console.ReadLine());

            if (retiro > saldo)
            {
                Console.WriteLine("Fondos insuficientes");
            }

            if(retiro%1000 == 0)
            {
                Console.WriteLine("Operacion completada");
            }
            else
            {
                Console.WriteLine("Solo billetes de 1000");
            }

        }
    }
}

//8. Comparador de Tres:    SIN TERMINAR

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Primer numero:");
            int primerNumero;
            primerNumero = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Segundo numero");
            int segundoNumero;
            segundoNumero = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Tercer numero");
            int tercerNumero;
            tercerNumero = Convert.ToInt32(Console.ReadLine());

         
            if (tercerNumero >= primerNumero || tercerNumero >= segundoNumero)
            {
                if (tercerNumero > segundoNumero && tercerNumero > primerNumero)
                {
                    Console.WriteLine(tercerNumero+" es el mayor");
                }               
            }
            if (segundoNumero >= primerNumero || segundoNumero >= primerNumero)
            {
                if (segundoNumero > tercerNumero && segundoNumero > primerNumero)
                {
                    Console.WriteLine(segundoNumero + " es el mayor");
                }
            }
            if (primerNumero >= tercerNumero || primerNumero >= segundoNumero)
            {
                if (primerNumero > tercerNumero && primerNumero > segundoNumero)
                {
                    Console.WriteLine(primerNumero + " es el mayor");
                }
            }
            if (segundoNumero == primerNumero && tercerNumero == segundoNumero)
            {
                Console.WriteLine(primerNumero + " es el mayor");
            }


            // No encontré una forma corta de hacerlo anidado con else if sin que sea imposiblemente largo, y me cofundi
        }
    }
}

// 9. Chiqui Tapia 2.0 - Estacionamiento mejorado:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication3
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Cuantas horas dejo el auto en el estacionamiento?");

            int horas;
            horas = Convert.ToInt32(Console.ReadLine());

            int extra;
            extra = ((horas - 1) * 1600) + 4000;

            if (horas <= 1)
            {
                Console.WriteLine("Debes 4000$");
            }
            else if (horas > 1)
            {
                Console.WriteLine("Debes "+extra);
            }


        }
    }
}

10(20). Gestión de Inventario y Desperdicio:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApplication3
{
    class Program
    {
        static void Main(string[] args)
        {

            Console.WriteLine("Cantidad de facturas al inicio del dia");
            int facturas;
            facturas = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Cantidad de docenas completas vendidas");
            int ventas;
            ventas = Convert.ToInt32(Console.ReadLine());


            Console.WriteLine("Precio por docena?");
            int precio;
            precio = Convert.ToInt32(Console.ReadLine());


            int sobras;
            sobras = facturas - (ventas * 12);

            int recaudos;
            recaudos = precio * ventas;


            Console.WriteLine("Sobraron " + sobras + " facturas");
            Console.WriteLine("Se recaudaron " + recaudos + "$ fondos");

            if (sobras > 6)
            {
                Console.WriteLine("Alerta, exceso de produccion");
            }

            if (sobras < 6)
            {
                Console.WriteLine("Produccion estable");
            }

        }
    }
}
