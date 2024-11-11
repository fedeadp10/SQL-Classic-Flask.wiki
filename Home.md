1. Inyección SQL Clásica en Flask
Aquí está el código de ejemplo para una API en Flask que contiene una vulnerabilidad de inyección SQL:

from flask import Flask, request
import sqlite3

# Creamos un nuevo sitio web
app = Flask(__name__)

# Especificamos que el sitio web tendrá una URL en el directorio /classic, por ejemplo: misitio.com/classic
@app.route('/classic')
def classic_sql_injection():
    # la variable "id" se recibe de la URL, por ejemplo: misitio.com/classic?id=1
    user_id = request.args.get('id')

    conn = sqlite3.connect('example.db')
    cur = conn.cursor()   
    # Aquí está la vulnerabilidad, la variable user_id podría contener cualquier valor, incluidas instrucciones SQL.
    query = f"SELECT * FROM users WHERE id = {user_id}"  # Código vulnerable
    cur.execute(query)
    result = cur.fetchone()
    conn.close()
    
    if result:
        return f"Usuario encontrado: {result}"
    return "Usuario no encontrado"

if __name__ == "__main__":
    app.run(debug=True)
