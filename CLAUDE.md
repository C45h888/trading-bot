# CLAUDE.md - AI Assistant Guide for Trading Bot

## Purpose of This Document

This file serves as a comprehensive guide for AI assistants (like Claude) working on this trading bot codebase. It documents the project structure, development workflows, conventions, and critical considerations specific to algorithmic trading systems.

**Last Updated:** 2025-11-17
**Repository:** trading-bot
**Project Stage:** Early Development

---

## Project Overview

### What This Project Does
This is an algorithmic trading bot designed to automate trading strategies. The system should:
- Execute automated trading strategies
- Monitor market conditions in real-time
- Manage risk and position sizing
- Handle order execution and portfolio management
- Log all trading activities for audit and analysis

### Technology Stack
*To be determined as the project evolves*

Expected technologies may include:
- **Language:** Python (common for trading bots) or JavaScript/TypeScript
- **Data Sources:** Exchange APIs (e.g., Binance, Coinbase, Interactive Brokers)
- **Database:** For storing historical data and trade logs
- **Monitoring:** Logging and alerting systems
- **Deployment:** Docker containers or cloud services

---

## Repository Structure

### Current State
```
trading-bot/
├── README.md           # Project documentation
├── CLAUDE.md          # This file - AI assistant guide
└── .git/              # Git repository
```

### Expected Structure (as project grows)
```
trading-bot/
├── src/               # Source code
│   ├── strategies/    # Trading strategy implementations
│   ├── data/          # Data fetching and processing
│   ├── execution/     # Order execution logic
│   ├── risk/          # Risk management
│   └── utils/         # Utility functions
├── tests/             # Test suite
│   ├── unit/          # Unit tests
│   └── integration/   # Integration tests
├── config/            # Configuration files
│   ├── strategies/    # Strategy configurations
│   └── exchanges/     # Exchange API configurations
├── data/              # Local data storage (should be gitignored)
├── logs/              # Log files (should be gitignored)
├── docs/              # Additional documentation
├── scripts/           # Deployment and utility scripts
├── .env.example       # Example environment variables
├── .gitignore         # Git ignore rules
├── requirements.txt   # Python dependencies (if Python)
├── package.json       # Node dependencies (if Node.js)
└── docker-compose.yml # Docker configuration
```

---

## Development Workflows

### Setting Up Development Environment

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd trading-bot
   ```

2. **Install dependencies**
   - Python: `pip install -r requirements.txt`
   - Node.js: `npm install`

3. **Configure environment variables**
   - Copy `.env.example` to `.env`
   - Fill in API keys and credentials (NEVER commit these)

4. **Run tests**
   - Ensure all tests pass before starting development

### Git Branching Strategy

- **Main branch:** `main` or `master` - Production-ready code
- **Feature branches:** `claude/<feature-description>-<session-id>` for AI-assisted development
- **Development branches:** `dev` or `develop` for integration testing

### Making Changes

1. **Always work on feature branches**
   - Create a new branch for each feature or fix
   - Use descriptive branch names

2. **Write tests first (TDD approach recommended)**
   - Write unit tests for new functionality
   - Ensure tests cover edge cases
   - Run tests before committing

3. **Commit frequently with clear messages**
   - Use conventional commit format:
     - `feat: add new strategy implementation`
     - `fix: correct order execution logic`
     - `docs: update API documentation`
     - `test: add unit tests for risk calculator`

4. **Push to remote**
   ```bash
   git push -u origin <branch-name>
   ```

---

## Key Conventions

### Code Style

**To be established based on chosen language:**

- **Python:**
  - Follow PEP 8 style guide
  - Use type hints for function signatures
  - Docstrings for all public functions and classes
  - Max line length: 88 (Black formatter)

- **JavaScript/TypeScript:**
  - Use ESLint and Prettier
  - Prefer TypeScript for type safety
  - Use async/await over callbacks
  - Max line length: 100

### Naming Conventions

- **Functions/Methods:** Use descriptive verb-noun pairs
  - `calculate_position_size()`, `execute_market_order()`, `fetch_market_data()`

- **Classes:** PascalCase with clear, descriptive names
  - `TradingStrategy`, `RiskManager`, `OrderExecutor`

- **Constants:** UPPER_CASE_WITH_UNDERSCORES
  - `MAX_POSITION_SIZE`, `DEFAULT_STOP_LOSS`, `API_TIMEOUT`

- **Variables:** snake_case (Python) or camelCase (JavaScript)
  - `current_price`, `available_balance`

### File Organization

- **One class per file** (unless tightly coupled)
- **Group related functionality** in modules/packages
- **Keep configuration separate** from code
- **Never hardcode credentials** - use environment variables

---

## Critical Trading Bot Considerations

### Security

🚨 **CRITICAL SECURITY PRACTICES:**

1. **API Keys and Secrets**
   - NEVER commit API keys, secrets, or credentials
   - Use environment variables or secure vaults
   - Add `.env`, `config/secrets.*`, and credential files to `.gitignore`
   - Use read-only API keys when possible
   - Implement IP whitelisting where supported

2. **Input Validation**
   - Validate all external data (API responses, user inputs)
   - Sanitize data before database operations
   - Implement rate limiting on API calls

3. **Error Handling**
   - Never expose sensitive information in error messages
   - Log errors securely without revealing credentials
   - Implement proper exception handling for all API calls

### Risk Management

🎯 **ESSENTIAL RISK CONTROLS:**

1. **Position Sizing**
   - Implement maximum position size limits
   - Calculate position sizes based on account balance
   - Never risk more than a defined percentage per trade

2. **Stop Losses**
   - Always implement stop-loss mechanisms
   - Consider both percentage-based and time-based stops
   - Test stop-loss execution in various market conditions

3. **Circuit Breakers**
   - Implement daily loss limits
   - Add mechanisms to halt trading after consecutive losses
   - Include manual kill-switch functionality

4. **Validation**
   - Validate order parameters before submission
   - Check account balance before placing orders
   - Implement sanity checks on price and quantity

### Testing

✅ **REQUIRED TESTING PRACTICES:**

1. **Unit Tests**
   - Test all strategy logic independently
   - Mock external API calls
   - Test edge cases and error conditions
   - Aim for >80% code coverage

2. **Backtesting**
   - Test strategies on historical data
   - Use walk-forward analysis
   - Account for transaction costs and slippage
   - Document backtesting results

3. **Paper Trading**
   - Test in simulated environment before live trading
   - Run for sufficient time to validate strategy
   - Monitor for bugs and unexpected behavior

4. **Integration Tests**
   - Test API connectivity
   - Verify order execution flow
   - Test error recovery mechanisms

### Logging and Monitoring

📊 **LOGGING REQUIREMENTS:**

1. **Trade Logging**
   - Log every order (placed, filled, cancelled)
   - Record timestamps, prices, quantities, fees
   - Store logs persistently for audit trail

2. **System Monitoring**
   - Log API errors and connectivity issues
   - Monitor system performance metrics
   - Alert on unusual behavior or errors

3. **Performance Tracking**
   - Track P&L (profit and loss)
   - Monitor win rate and risk/reward ratios
   - Calculate drawdown and other risk metrics

---

## Configuration Management

### Environment Variables

Required environment variables (example):
```bash
# Exchange API
EXCHANGE_API_KEY=your_api_key
EXCHANGE_API_SECRET=your_api_secret
EXCHANGE_NAME=binance

# Database
DATABASE_URL=postgresql://localhost/tradingbot
DATABASE_PASSWORD=secure_password

# Trading Parameters
MAX_POSITION_SIZE=1000
STOP_LOSS_PERCENTAGE=2.0
ENABLE_LIVE_TRADING=false  # Safety: default to paper trading

# Monitoring
LOG_LEVEL=INFO
ALERT_EMAIL=your@email.com
```

### Strategy Configuration

- Store strategy parameters in separate config files
- Use JSON or YAML for configuration
- Version control strategy configs
- Document all parameters with comments

---

## Common Tasks for AI Assistants

### When Implementing New Features

1. **Understand the context**
   - Read existing code to understand patterns
   - Check for similar implementations
   - Review relevant tests

2. **Consider trading implications**
   - How does this affect risk management?
   - Could this cause unintended trades?
   - What happens if this fails during live trading?

3. **Implement defensively**
   - Add input validation
   - Handle errors gracefully
   - Add comprehensive logging
   - Write tests first

4. **Document thoroughly**
   - Update this CLAUDE.md if structure changes
   - Add inline comments for complex logic
   - Document API changes
   - Update README.md if user-facing changes

### When Debugging

1. **Check logs first**
   - Review error messages and stack traces
   - Look for patterns in log files
   - Check timestamps around the issue

2. **Verify external dependencies**
   - API connectivity and rate limits
   - Database connections
   - Network issues

3. **Test in isolation**
   - Reproduce in test environment
   - Use paper trading mode
   - Add debug logging

### When Reviewing Code

1. **Security first**
   - Check for hardcoded credentials
   - Verify input validation
   - Review error handling

2. **Trading logic**
   - Verify risk management rules
   - Check order validation
   - Review position sizing calculations

3. **Code quality**
   - Check for code duplication
   - Verify tests exist and pass
   - Review documentation

---

## Performance Considerations

### Optimization Priorities

1. **Correctness over speed**
   - Accurate trade execution is paramount
   - Don't sacrifice reliability for performance

2. **API Rate Limits**
   - Respect exchange rate limits
   - Implement exponential backoff
   - Cache data where appropriate

3. **Latency**
   - For high-frequency strategies, minimize latency
   - Use websockets instead of polling where possible
   - Optimize critical path code

---

## Deployment

### Pre-Deployment Checklist

- [ ] All tests pass
- [ ] Backtesting completed with acceptable results
- [ ] Paper trading tested for adequate period
- [ ] Risk limits configured correctly
- [ ] API keys are production keys with appropriate permissions
- [ ] Monitoring and alerting configured
- [ ] Kill-switch mechanism tested
- [ ] Rollback plan prepared

### Deployment Process

1. **Start in paper trading mode**
2. **Monitor for 24-48 hours**
3. **Gradually increase position sizes**
4. **Monitor continuously during early live trading**
5. **Keep kill-switch readily accessible**

---

## Troubleshooting

### Common Issues

1. **API Connection Errors**
   - Check API key permissions
   - Verify IP whitelist
   - Check rate limits

2. **Order Execution Failures**
   - Verify account balance
   - Check order parameters
   - Review exchange status

3. **Unexpected Trades**
   - Check strategy logic
   - Review recent code changes
   - Examine logs around trade time

---

## Resources

### Documentation
- Exchange API documentation
- Trading strategy references
- Risk management guidelines

### Tools
- Backtesting frameworks
- Paper trading platforms
- Monitoring dashboards

---

## Contact and Support

### Emergency Procedures

🚨 **If live trading issues occur:**
1. **STOP THE BOT IMMEDIATELY**
2. Check open positions
3. Review recent trades
4. Check account balance
5. Investigate logs
6. Do not restart until issue is identified

### Getting Help

- Review this CLAUDE.md document
- Check README.md for project-specific information
- Review test files for usage examples
- Check logs for error details

---

## Version History

| Date       | Changes                                          | Updated By    |
|------------|--------------------------------------------------|---------------|
| 2025-11-17 | Initial CLAUDE.md creation for new repository   | Claude        |

---

## Notes for AI Assistants

### General Principles

1. **Safety First**
   - Trading bots handle real money
   - Always consider the worst-case scenario
   - Implement multiple layers of safety checks

2. **Be Conservative**
   - Prefer proven patterns over clever solutions
   - Default to paper trading mode
   - Include extensive error handling

3. **Document Everything**
   - Explain complex trading logic
   - Document assumptions
   - Update this file when structure changes

4. **Test Thoroughly**
   - Never skip tests for trading logic
   - Consider edge cases
   - Test error conditions

5. **Ask When Uncertain**
   - Clarify requirements before implementing
   - Confirm trading logic understanding
   - Verify risk parameters

### Red Flags to Watch For

❌ **Never:**
- Commit API keys or secrets
- Disable safety checks without explicit approval
- Skip testing for trading logic
- Hardcode trading parameters that should be configurable
- Deploy directly to live trading without testing

⚠️ **Be Cautious:**
- When modifying risk management code
- When changing order execution logic
- When updating position sizing calculations
- When altering stop-loss mechanisms

✅ **Always:**
- Validate inputs
- Log important events
- Handle errors gracefully
- Test before deploying
- Use paper trading first

---

**Remember:** This is a trading system that will handle real financial assets. Code quality, security, and risk management are not optional. When in doubt, ask for clarification and err on the side of caution.
