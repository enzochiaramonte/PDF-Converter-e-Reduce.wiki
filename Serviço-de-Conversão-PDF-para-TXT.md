Serviço de Conversão PDF para TXT

from flask import Flask, request, jsonify
import os
import subprocess
app = Flask(__name__)
@app.route('/convert-to-txt', methods=['POST'])
def convert_to_txt():
 file = request.files['file']
 filename = file.filename
 filepath = os.path.join('/tmp', filename)
 file.save(filepath)
 
 output_filepath = os.path.join('/tmp', f"{os.path.splitext(filename)[0]}.txt")
 subprocess.run(['pdftotext', filepath, output_filepath])
 
 return jsonify({'download_link': f'/download/{output_filepath}'})
if __name__ == '__main__':
 app.run(host='0.0.0.0', port=5001)