En esta página encontrarás una guía sobre las herramientas esenciales para los diferentes sistemas operativos, cómo instalarlas y algunos consejos sobre cómo usarlas.

## 📑 Índice

1. [💻 Herramientas para Windows](#herramientas-para-windows)
2. [🍏 Herramientas para macOS](#herramientas-para-macos)
3. [🐧 Herramientas para Linux](#herramientas-para-linux)
4. [📚 Recursos Adicionales](#recursos-adicionales)

---

## 💻 Herramientas para Windows

**1. 🐧 Windows Subsystem for Linux (WSL)**  
- **Descripción**: Permite ejecutar distribuciones de Linux dentro de Windows sin necesidad de una máquina virtual.
- **Instalación**:  
  1. Abre **PowerShell** como administrador.
  2. Ejecuta el comando:  
     ```powershell
     wsl --install
     ```
  3. Selecciona la distribución de Linux que prefieras.
- **Uso**: Una vez instalado, puedes abrir una terminal de Linux directamente en Windows.

**2. 🔧 Git**  
- **Descripción**: Control de versiones distribuido.
- **Instalación**: Descarga desde [Git para Windows](https://git-scm.com/download/win).
- **Uso**: Después de la instalación, puedes usarlo desde la línea de comandos o Git Bash.

**3. 📝 Visual Studio Code (VS Code)**  
- **Descripción**: Editor de código ligero con muchas extensiones.
- **Instalación**: Descárgalo desde la página oficial de [VS Code](https://code.visualstudio.com/).
- **Uso**: Abre cualquier carpeta o proyecto con VS Code y aprovecha sus extensiones para lenguajes y herramientas.

---

## 🍏 Herramientas para macOS

**1. 🍺 Homebrew**  
- **Descripción**: El gestor de paquetes para macOS.
- **Instalación**:  
  1. Abre la terminal y ejecuta:  
     ```bash
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
     ```
  2. Sigue las instrucciones en la terminal.
- **Uso**: Después de instalar, puedes instalar herramientas con comandos como:
  ```bash
  brew install git
  ```

**2. 🖥️ iTerm2**

- **scripción**: Un terminal avanzado para macOS.
- **Instalación**: Descarga desde iTerm2.
- **Uso**: Ofrece más funciones avanzadas que la terminal predeterminada de macOS.
3. 🛠️ Xcode Command Line Tools

- **Descripción**: Herramientas necesarias para el desarrollo en macOS.
- **Instalación**:
Ejecuta en la terminal:
```bash
 xcode-select --install
```


- **Uso**: Necesario para usar Homebrew y otras herramientas de desarrollo.

#🐧 Herramientas para Linux
1. 📦 APT (Advanced Package Tool)

- **Descripción**: Gestor de paquetes en distribuciones basadas en Debian (como Ubuntu).
- **Instalación**: Viene preinstalado en la mayoría de las distribuciones basadas en Debian.
- **Uso**: Instala software con el comando:
```bash
sudo apt install nombre-paquete
```
2. 🔧 Git

- **Descripción**: Control de versiones distribuido.
- **Instalación**:
```bash
sudo apt install git
```
- **Uso**: Igual que en los otros sistemas operativos.
3. 📝 VS Code

- **Instalación**:
```bash
sudo snap install --classic code
```
- **Uso**: Como en macOS y Windows, puedes instalar extensiones y trabajar en cualquier tipo de proyecto.
# 📚 Recursos Adicionales
[Documentación oficial de Git](https://git-scm.com/doc)
[Visual Studio Code Marketplace](https://marketplace.visualstudio.com/vscode)
[Documentación de Homebrew](https://brew.sh/)

