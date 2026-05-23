Event Aggregator is a web application that allows students to discover events, organizers to create/manage events, and admins to verify organizers.

It solves the problem of scattered event information by bringing everything into one platform.

🚀 Features
👨‍🎓 Student
Register & login
Browse events
Register / unregister for events
View registered events dashboard
🧑‍💼 Organizer
Register with proof (approval required)
Create, edit, delete events
View student registrations
👨‍💻 Admin
Approve/reject organizers
Generate secret codes for organizers
🛠 Tech Stack
Frontend: HTML, CSS, Bootstrap
Backend: Flask
Database: Supabase
Authentication: Flask-Login
Forms: Flask-WTF
📂 Project Structure
Event-Aggregator/
│
├── app.py
├── forms.py
├── supabase_client.py
├── templates/
├── static/
├── requirements.txt
└── .env
Forms handled via Flask-WTF
Main backend logic in Flask app
Supabase connection setup
⚙️ Installation
git clone https://github.com/anirudhchekkilla-wq/event-aggregator.git
cd event-aggregator
pip install -r requirements.txt
🔑 Environment Variables

Create a .env file:


▶️ Run the App
python app.py
💡 Future Improvements
Event recommendations (AI-based)
Resume-based event suggestions
Notifications system
Payment integration
🤝 Contributing

Pull requests are welcome!

📜 License

MIT License
