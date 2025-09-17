### **Want to Help Build LeagueWizard?**

Awesome! We'd love to have your help.
Here’s how to get your development environment set up.

### Option 1: The Easy Way with `make`

If you have `make` installed, you can get set up with a single command.

```sh
make
```

This will create the virtual env and install all the necessary dependencies for you.

### Option 2: The Manual Way

If you prefer to set things up step-by-step, here’s how to do it with `uv`.

#### 1. Get the Code

First, you'll want to fork the repository and then clone it to your local machine.

```sh
git clone https://github.com/YOUR_USERNAME/leaguewizard.git
cd leaguewizard
```

### 2. Set Up Your Environment

We'll use `uv` to create and manage the virtual environment.

```sh
# Create a virtual environment using uv
uv venv

# Activate it
.venv\Scripts\activate

```

### 3. Install Dependencies

Now, install the necessary packages with `uv`.

```sh
uv sync --dev
```

### 4. Run from Source

You can run the application directly from the source code with this command:

```sh
uv run leaguewizard
```

### 5. Making Changes

Ready to contribute?

1. Create a new branch for your feature or bugfix.
2. Make your changes.
3. Push your branch to your fork and open a pull request!

We appreciate you helping out!

###

#### **Navigation**

- [Home](https://github.com/amburgao/leaguewizard/wiki)
- [Getting Started](<https://github.com/amburgao/leaguewizard/wiki/Getting Started>)
- [Configuration](https://github.com/amburgao/leaguewizard/wiki/Configuration)
- [Development](https://github.com/amburgao/leaguewizard/wiki/Development)
- [API Reference](<https://github.com/amburgao/leaguewizard/wiki/API Reference>)
