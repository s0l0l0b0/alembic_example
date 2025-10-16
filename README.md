# Alembic Database Migration Example

This is a simple Python project demonstrating how to use Alembic for database migrations with SQLAlchemy. It covers initializing Alembic, configuring it with SQLAlchemy models, and managing schema changes through a series of migrations.

## Table of Contents

*   [Prerequisites](#prerequisites)
*   [Installation](#installation)
*   [Project Structure](#project-structure)
*   [Usage](#usage)
    *   [Step 1: Create the First Migration](#step-1-create-the-first-migration)
    *   [Step 2: Apply the Migration](#step-2-apply-the-migration)
    *   [Step 3: Add a New Column](#step-3-add-a-new-column)
    *   [Step 4: Check for Changes](#step-4-check-for-changes)
    *   [Step 5: Apply the New Migration](#step-5-apply-the-new-migration)
    *   [Step 6: Downgrade a Migration](#step-6-downgrade-a-migration)

## Prerequisites

Make sure you have the following installed:
*   Python 3.x
*   A text editor or IDE (e.g., VS Code)

## Installation

1.  **Clone this repository** (or if you are building from scratch, skip this step).
2.  **Navigate to the project directory**:
    ```sh
    cd alembic_example
    ```
3.  **Create and activate a virtual environment**:
    ```sh
    python3 -m venv venv
    source venv/bin/activate
    ```
4.  **Install the necessary packages**:
    ```sh
    pip install alembic sqlalchemy
    ```

## Project Structure

The project has the following key files and directories:

```
alembic_example/
├── alembic/
│   ├── versions/
│   ├── env.py
│   └── ...
├── alembic.ini
├── models.py # Defines the SQLAlchemy models
└── README.md # This file
```

## Usage

### Step 1: Create the First Migration

The first step is to initialize the Alembic environment and create the first migration script based on the `User` model in `models.py`.

```sh
# Initialize Alembic (if you haven't already)
alembic init alembic

# Create the first migration script
alembic revision --autogenerate -m "create users table" 
```

This command will create a new Python file in the alembic/versions directory.

### Step 2: Apply the Migration

To run the migration and create the users table in your database (app.db in this case), use the upgrade command.

```sh
alembic upgrade head
```

### Step 3: Add a New Column

Let's simulate a schema change. Open models.py and add an email column to the User model.

```python
# models.py
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(String)
    email = Column(String) # New column added here

    def __repr__(self):
        return f"<User(name='{self.name}', email='{self.email}')>"
```

### Step 4: Check for Changes

You can check if there are pending migrations by using the check command.

```sh
alembic check
```

Alembic will detect the new email column and indicate that a new revision is needed.

### Step 5: Apply the New Migration

Now, create a new migration script for the email column and apply it.

```sh
# Create the migration script for the new column
alembic revision --autogenerate -m "add email column to users"

# Apply the new migration
alembic upgrade head
```

### Step 6: Downgrade a Migration

If you need to revert a change, you can use the downgrade command.

```sh
# Revert the last migration (adding the email column)
alembic downgrade -1
```

This will remove the email column from your users table.
