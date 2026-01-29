# Contributing to Anonymous Chat

First off, thank you for considering contributing to Anonymous Chat! It's people like you that make this project better.

## Code of Conduct

By participating in this project, you are expected to uphold our code of conduct:
- Be respectful and inclusive
- Be patient and welcoming
- Be considerate and constructive
- Focus on what is best for the community

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples**
- **Describe the behavior you observed and what you expected**
- **Include screenshots if relevant**
- **Note your browser and version**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description of the proposed feature**
- **Explain why this enhancement would be useful**
- **List any alternative solutions you've considered**

### Pull Requests

1. Fork the repo and create your branch from `main`
2. Make your changes
3. Test your changes thoroughly
4. Update the README.md if needed
5. Write a clear commit message
6. Submit a pull request

#### Pull Request Guidelines

- Keep pull requests focused on a single feature or fix
- Write clear, concise commit messages
- Include screenshots for UI changes
- Update documentation as needed
- Follow the existing code style
- Test across different browsers if possible

## Development Setup

### Prerequisites

- A modern web browser
- A text editor (VS Code, Sublime Text, etc.)
- Basic knowledge of HTML, CSS, and JavaScript

### Local Development

```bash
# Clone your fork
git clone https://github.com/your-username/anonymous-chat-app.git

# Navigate to directory
cd anonymous-chat-app

# Create a new branch
git checkout -b feature/my-new-feature

# Make your changes and test
open index.html

# Commit your changes
git add .
git commit -m "Add some feature"

# Push to your fork
git push origin feature/my-new-feature
```

### Testing Checklist

Before submitting a pull request, ensure:

- [ ] Code works in Chrome, Firefox, Safari, and Edge
- [ ] Responsive design works on mobile devices
- [ ] No console errors
- [ ] Messages send and receive correctly
- [ ] Link sharing works properly
- [ ] Code follows existing style patterns
- [ ] Comments added for complex logic

## Style Guide

### JavaScript

- Use meaningful variable names
- Add comments for complex logic
- Use ES6+ features consistently
- Keep functions small and focused
- Handle errors appropriately

### CSS

- Use existing CSS custom properties
- Maintain consistent spacing
- Follow BEM naming when adding classes
- Keep selectors specific but not overly complex
- Add comments for non-obvious styles

### HTML

- Use semantic HTML5 elements
- Maintain proper indentation
- Keep accessibility in mind
- Use meaningful IDs and classes

## Project Structure

```
anonymous-chat-app/
├── index.html          # Main application file
├── README.md           # Project documentation
├── LICENSE             # MIT License
├── CONTRIBUTING.md     # This file
└── .gitignore         # Git ignore rules
```

## Feature Ideas

Looking for something to work on? Here are some ideas:

**Easy:**
- Add color themes
- Improve mobile responsiveness
- Add message timestamps in more formats
- Create a favicon
- Add keyboard shortcuts guide

**Medium:**
- Implement message reactions
- Add typing indicators
- Create username feature (optional)
- Add message search
- Implement chat history export

**Advanced:**
- End-to-end encryption
- File sharing capability
- Video/voice chat integration
- Backend storage implementation
- Progressive Web App (PWA) support

## Questions?

Feel free to open an issue with the `question` label if you have any questions about contributing!

## Recognition

Contributors will be recognized in the README.md file. Thank you for your contributions! 🎉
