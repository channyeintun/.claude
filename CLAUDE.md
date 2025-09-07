# Project Structure Documentation Requirements

## CRITICAL: CLAUDE.md Maintenance
**ALWAYS maintain accurate project structure documentation in CLAUDE.md**

### Required Actions:
1. **Before any file operations**: Check if CLAUDE.md exists
2. **If CLAUDE.md doesn't exist**: Create it with current project structure
3. **After ANY file/directory changes**: Update CLAUDE.md immediately
4. **Include in CLAUDE.md**:
   - Complete directory tree
   - Purpose of each major directory/file
   - Key dependencies and their roles
   - Entry points and main configurations
   - Any special naming conventions or patterns

### File Change Triggers:
- Creating new files/directories
- Deleting files/directories  
- Renaming files/directories
- Moving files/directories
- Adding new dependencies
- Changing project configuration

### CLAUDE.md Structure:
```markdown
# Project: [Project Name]

## Project Structure
```
[directory tree]
```

## Directory Descriptions
- `src/`: Main source code
- `tests/`: Test files
- `config/`: Configuration files
- [etc...]

## Key Files
- `package.json`: Dependencies and scripts
- `README.md`: Project overview
- [etc...]

## Dependencies
### Production
- [list key dependencies and their purpose]

### Development  
- [list dev dependencies and their purpose]
```

### Automation:
- Always end file operations with: "Updated CLAUDE.md to reflect project changes"
- If structure becomes complex, suggest organizing principles
- Maintain consistency in documentation style

**Remember: CLAUDE.md is the single source of truth for project structure - keep it current!**