Serviço de Log

from flask import Flask, request, jsonify
import os
app = Flask(__name__)
# Token para autenticação
AUTH_TOKEN = 'secrettoken123'
@app.route('/log', methods=['POST'])
def log():
 token = request.headers.get('Authorization')
 if token != AUTH_TOKEN:
 log_unauthorized_access()
 return jsonify({'error': 'Unauthorized'}), 403
 data = request.get_json()
 log_message = data.get('message')
 with open('/var/log/service.log', 'a') as log_file:
 log_file.write(log_message + '\n')
 return jsonify({'status': 'logged'})
def log_unauthorized_access():
 with open('/var/log/unauthorized_access.log', 'a') as log_file:
 log_file.write('Unauthorized access attempt detected\n')
if __name__ == '__main__':
 app.run(host='0.0.0.0', port=5003)