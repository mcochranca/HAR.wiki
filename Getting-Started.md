**Prerequisites:**

- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **SQLite** (or another relational database)
- **TypeScript**

**Installation Steps:**

1. **Clone the Repository:**

   ```bash
   git clone https://github.com/yourusername/har-system.git
   cd har-system
   ```

2. **Install Dependencies:**

   ```bash
   npm install
   ```

3. **Set Up the Database:**

   - The application uses SQLite by default.
   - The `DatabaseManager` will create necessary tables upon initialization.

4. **Configure the Application:**

   - Copy the example configuration file:

     ```bash
     cp src/config/config.example.ts src/config/config.ts
     ```

   - Update `src/config/config.ts` with your settings.

5. **Build the Application:**

   ```bash
   npm run build
   ```

6. **Start the Application:**

   ```bash
   npm run dev
   ```

**Note:** For detailed configuration options, see the [Configuration](#configuration) section.