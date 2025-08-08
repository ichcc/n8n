# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository serves as a collection point for tools, flows, and source materials for different automation workflows. It acts as a central hub for various n8n-related resources and development sessions.

## Git Configuration

For git operations, use GitHub CLI with the specific user:
```bash
gh auth switch --user ichcc
```

## Session Management System

This repository includes a structured session management system for tracking development work:

### Session Commands
- `/project:session-start [name]` - Start a new development session
- `/project:session-update [notes]` - Add notes to the current session  
- `/project:session-end` - End session with comprehensive summary
- `/project:session-list` - List all session files
- `/project:session-current` - Show current session status
- `/project:session-help` - Display help information

### Session Documentation Structure
Sessions are stored in `.claude/sessions/` with format: `YYYY-MM-DD-HHMM-name.md`

Each session includes:
- Initial goals and context
- Progress updates throughout the session
- Git changes and commits made
- Completed tasks and accomplishments
- Lessons learned and future considerations

## Directory Structure

- `commands/` - Session management command definitions
- `sessions/` - Active session tracking
- `.claude/` - Claude-specific configuration
- `YT2Telegram/` - YouTube tech channel OPML feeds collection

## Development Workflow

1. Start sessions when beginning focused work periods
2. Update sessions regularly with progress notes
3. End sessions with comprehensive summaries including git changes
4. Use sessions to maintain context across different work periods

## Important Notes

- This repository is designed for collecting and organizing various automation tools and flows
- Session management helps maintain detailed documentation of all development work
- Always document significant changes and decisions in the active session