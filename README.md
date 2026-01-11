Agent capabilities:
- SPA-safe: Waits for dynamic content with stabilization loop (up to 8 retries)
- Cookie wall handling: Auto-clicks "Accept" buttons if blocking
- Two fill modes: Explicit (user-provided values) or autonomous (safe synthetic data)
- All input types: text, checkbox, radio, dropdown, file upload
- Multi-step forms: Handles wizard-style forms with Next/Continue buttons
- Validation recovery: Detects and fixes validation errors
- Safe by default: Never submits unless submit: true, skips sensitive fields (SSN, credit card, etc.)

Usage examples:

### Autonomous fill (synthetic data)
@form-filler url: https://example.com/contact

### Explicit fill with custom values
@form-filler url: https://example.com/signup
fields: {"email": "john@company.com", "name": "John Doe"}

### Fill and submit
@form-filler url: https://example.com/newsletter submit: true