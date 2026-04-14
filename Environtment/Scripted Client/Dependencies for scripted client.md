## Docker

- Download Docker Desktop:
    
    🔗 [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
    
- Install it (choose **WSL2 backend** if possible, faster than Hyper-V).
    
- Restart your computer.
    
- Open PowerShell and test:
    
    ```powershell
    docker --version
    docker compose version
    
    ```
    

For both End **Server** and **client** (folder)

### On Windows:

```bash
.\\.venv\\Scripts\\activate
```

### On macOS/Linux:

```bash
source .venv/bin/activate
```

# Client

### requests

```bash
pip install requests
```

```bash
pip show requests
```

## faker

👉 Run

```powershell
python -m pip install faker
```

Then confirm:

```powershell
python -m pip show faker
```

# Server

### flask

```bash
pip install flask
```