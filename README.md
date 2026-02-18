# KitabGhar - MediaFlow

A Flask-based web application for managing and sharing books. Users can upload PDF books, browse the collection, and manage their profiles with role-based access (Reader, Author, Admin).

## Features

- **User Authentication**: Register and login with role-based access
- **Book Upload**: Authors can upload PDF files (up to 300MB)
- **Book Browsing**: Browse all uploaded books with search and filtering
- **User Profiles**: View personal information and uploaded books (for authors)
- **Admin Panel**: Administrative functions for managing users and content
- **Responsive Design**: Clean, modern web interface

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/sumanm202/KitabGhar.git
   cd KitabGhar
   ```

2. **Set up Python environment**:
   - Ensure you have Python 3.11 or higher installed
   - Create a virtual environment:
     ```bash
     python -m venv .venv
     ```
   - Activate the virtual environment:
     - Windows: `.venv\Scripts\activate`
     - macOS/Linux: `source .venv/bin/activate`

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   Or if using the pyproject.toml:
   ```bash
   pip install .
   ```

## Usage

1. **Run the application**:
   ```bash
   cd MediaFlow
   python app.py
   ```

2. **Access the web app**:
   Open your browser and go to `http://localhost:5000`

3. **Default accounts**:
   - No default admin account is created. Register a new user and manually set their role to 'admin' in the data_store.json file if needed.

## Project Structure

```
MediaFlow/
├── app.py              # Main Flask application
├── main.py             # Alternative entry point
├── pyproject.toml      # Project dependencies and metadata
├── static/             # CSS, JS, and other static files
│   ├── css/
│   └── js/
├── templates/          # HTML templates
├── uploads/            # Uploaded PDF files (created automatically)
├── data_store.json     # Data storage (users, books)
└── __pycache__/        # Python cache (ignored)
```

## Configuration

- **Upload Settings**: Configured for PDF files up to 300MB
- **Session Secret**: Set via `SESSION_SECRET` environment variable (defaults to development key)
- **Data Storage**: Uses JSON file for simplicity (not suitable for production)

## Troubleshooting

### Common Issues

1. **Port 5000 already in use**:
   - Change the port in `app.py`: `app.run(port=5001)`

2. **Permission errors on upload**:
   - Ensure the `uploads/` directory exists and is writable
   - Check file system permissions

3. **Import errors**:
   - Ensure all dependencies are installed: `pip install -e .`
   - Activate the virtual environment before running

4. **Database issues**:
   - The app uses a simple JSON file for data storage
   - If `data_store.json` is corrupted, delete it and restart (will create fresh)

### Development

- The app runs in debug mode by default
- Logs are output to console
- Static files are served from the `static/` directory

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source. Please check the repository for license details.

## Support

For issues or questions, please open an issue on the GitHub repository.