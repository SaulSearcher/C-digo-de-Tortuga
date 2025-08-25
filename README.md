# C-digo-de-Tortuga
Código de tortuga creado artificialmente
import turtle
import math

# Configuración de la ventana
pantalla = turtle.Screen()
pantalla.title("Gráfica de la función seno con Turtle")
pantalla.setworldcoordinates(-360, -1.5, 360, 1.5)  # Ejes: (xmin, ymin, xmax, ymax)

# Crear tortuga para dibujar
grafica = turtle.Turtle()
grafica.speed(0)   # Máxima velocidad de dibujo
grafica.penup()

# Dibujar ejes
ejes = turtle.Turtle()
ejes.speed(0)
ejes.penup()
ejes.goto(-360, 0)
ejes.pendown()
ejes.goto(360, 0)   # Eje X
ejes.penup()
ejes.goto(0, -1.5)
ejes.pendown()
ejes.goto(0, 1.5)   # Eje Y

# Dibujar la función seno
for x in range(-360, 361):
    y = math.sin(math.radians(x))  # Convertimos grados a radianes
    if x == -360:
        grafica.goto(x, y)
        grafica.pendown()
    else:
        grafica.goto(x, y)

# Mantener la ventana abierta
pantalla.mainloop()
