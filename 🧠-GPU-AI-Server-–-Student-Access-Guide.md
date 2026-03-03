<html>
<body>
Item | Value
-- | --
Server Name | GPU AI Lab Server
IP Address | 10.1.32.20
OS | Ubuntu Desktop 22.04
GPU | NVIDIA RTX PRO 6000
CUDA | 13.0
Python | 3.10
Environment | Conda (ai)
JupyterLab | Installed
Access Type | Local Network Only

<p>⚠ You must be connected to the same internal network (10.1.32.x).</p><hr><h1>🔐 1️⃣ Login Credentials</h1><p>Each student has:</p><ul><li><p>Personal Ubuntu username</p></li><li><p>Personal Ubuntu password</p></li></ul><p>You must <strong>not share</strong> your credentials.</p><hr><h1>🌐 2️⃣ Access JupyterLab (Browser Access – Recommended)</h1><h3>Step 1: Connect to lab network</h3><p>Make sure your laptop is connected to the same network.</p>
💻 2️⃣ SSH Access (Optional / Advanced Users)

If you need terminal access:

Windows (PowerShell):
ssh your_username@10.1.32.20
Mac/Linux:
ssh your_username@10.1.32.20

Then activate environment:

conda activate ai

Now you are inside the AI environment.

🐍 3️⃣ IMPORTANT: Always Activate Environment

Before running Python, always run:

conda activate ai

Check Python version:

python --version

Should show:

Python 3.10.x
<h3>Step 2: Open browser</h3><p>Go to:</p><pre><code>http://10.1.32.20:8888
</code></pre><h3>Step 3: Login</h3><p>Enter the Jupyter password provided by the administrator.</p><p>You will see JupyterLab interface.</p><hr><h1>💻 3️⃣ SSH Access (Advanced Users)</h1><p>If you prefer terminal access:</p><h3>On Windows (PowerShell):</h3><pre><code class="language-powershell">ssh your_username@10.1.32.20
</code></pre><h3>On Mac/Linux:</h3><pre><code class="language-bash">ssh your_username@10.1.32.20
</code></pre><p>Enter your Ubuntu password.</p><hr><h1>🐍 4️⃣ Python Environment</h1><p>All AI work must use the pre-configured environment:</p><pre><code>Conda Environment Name: ai
Python Version: 3.10
</code></pre><p>To activate in SSH:</p><pre><code class="language-bash">conda activate ai
</code></pre><p>Check GPU:</p><pre><code class="language-bash">nvidia-smi
</code></pre><p>Check PyTorch GPU:</p><pre><code class="language-python">import torch
torch.cuda.is_available()
</code></pre><p>Should return:</p><pre><code>True
</code></pre><hr><h1>📦 5️⃣ Installed Packages</h1><p>Main libraries installed:</p><ul><li><p>torch (CUDA enabled)</p></li><li><p>torchvision</p></li><li><p>numpy</p></li><li><p>pandas</p></li><li><p>matplotlib</p></li><li><p>seaborn</p></li><li><p>scikit-learn</p></li><li><p>scipy</p></li><li><p>jupyterlab</p></li></ul><p>If you need additional packages:</p><p>❌ DO NOT use sudo<br>❌ DO NOT install system-wide</p><p>Instead use:</p><pre><code class="language-bash">pip install --user package_name
</code></pre><p>OR inside Jupyter:</p><pre><code class="language-python">!pip install package_name
</code></pre><hr><h1>🧠 6️⃣ GPU Usage Rules</h1><p>This server is shared.</p><p>✔ Always monitor GPU usage:</p><pre><code class="language-bash">nvidia-smi
</code></pre><p>✔ Kill unused jobs<br>✔ Use batch sizes responsibly</p><p>❌ Do NOT run infinite loops<br>❌ Do NOT occupy 100% GPU for days<br>❌ Do NOT kill other users' processes</p><hr><h1>📁 7️⃣ File Storage</h1><p>Your work should be saved in:</p><pre><code>/home/your_username/
</code></pre><p>Do not store large datasets in:</p><pre><code>/opt/
/
/root/
</code></pre><p>For large datasets, ask administrator.</p><hr><h1>🔒 8️⃣ What You Are NOT Allowed To Do</h1><ul><li><p>No sudo commands</p></li><li><p>No system updates</p></li><li><p>No driver changes</p></li><li><p>No CUDA changes</p></li><li><p>No deleting shared environments</p></li><li><p>No modifying <code inline="">/etc/</code> files</p></li><li><p>No running crypto mining</p></li><li><p>No background persistent processes</p></li></ul><p>Violations will result in account suspension.</p><hr><h1>🚀 9️⃣ Recommended Workflow</h1><ol><li><p>SSH into server</p></li><li><p>Activate conda environment</p></li><li><p>Pull your GitHub repository</p></li><li><p>Work inside your home directory</p></li><li><p>Use JupyterLab for experiments</p></li><li><p>Monitor GPU</p></li><li><p>Shutdown notebooks when finished</p></li></ol><hr><h1>🧾 10️⃣ Example Workflow</h1><pre><code class="language-bash">ssh your_username@10.1.32.20
conda activate ai
git clone https://github.com/your-repo/project.git
cd project
jupyter lab
</code></pre><p>Or just use browser:</p><pre><code>http://10.1.32.20:8888
</code></pre><hr><h1>🆘 11️⃣ If Something Breaks</h1><p>If you see:</p><ul><li><p>CUDA not available</p></li><li><p>Jupyter not loading</p></li><li><p>Permission denied</p></li><li><p>GPU memory full</p></li></ul><p>Immediately contact administrator.</p><p>Do not attempt system fixes yourself.</p><hr><h1>📊 12️⃣ Resource Etiquette</h1><p>This is a shared academic GPU server.</p><p>Be professional.</p><ul><li><p>Clean up after experiments</p></li><li><p>Delete unused checkpoints</p></li><li><p>Avoid wasting storage</p></li><li><p>Be respectful of other users</p></li></ul><hr><h1>✅ 13️⃣ Quick Commands Cheat Sheet</h1><p>Check GPU:</p><pre><code class="language-bash">nvidia-smi
</code></pre><p>List processes:</p><pre><code class="language-bash">htop
</code></pre><p>Activate environment:</p><pre><code class="language-bash">conda activate ai
</code></pre><p>Start Jupyter manually:</p><pre><code class="language-bash">startlab
</code></pre><hr><h1>🎓 Good Practice</h1><ul><li><p>Use virtual environments if needed</p></li><li><p>Use GitHub for version control</p></li><li><p>Document your experiments</p></li><li><p>Keep notebooks clean</p></li></ul><hr><p>If you want, I can now:</p><ul><li><p>🔐 Upgrade this to a professional multi-user <strong>JupyterHub system</strong></p></li><li><p>📊 Add automatic GPU usage limits per student</p></li><li><p>🛡 Add per-user resource isolation</p></li><li><p>📦 Add shared dataset directory with proper permissions</p></li></ul><p>Just tell me your next goal.</p></body></html><!--EndFragment-->
</body>
</html>