Serviço de Redução de Resolução

from flask import Flask, request, jsonify
import subprocess
import os
app = Flask(__name__)
@app.route('/reduce-resolution', methods=['POST'])
def reduce_resolution():
 resolution = request.form['resolution']
 file = request.files['file']
 filename = file.filename
 filepath = os.path.join('/tmp', filename)
 file.save(filepath)
 output_filepath = os.path.join('/tmp', f"reduced_{filename}")
 subprocess.run(['gs', '-sDEVICE=pdfwrite', f'-dPDFSETTINGS=/{resolution}', '-
dNOPAUSE', '-dQUIET', '-dBATCH', f'-sOutputFile={output_filepath}', filepath])
 return jsonify({'download_link': f'/download/{output_filepath}'})
if __name__ == '__main__':
 app.run(host='0.0.0.0', port=5002)