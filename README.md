# Voice AI Receptionist - Cure Clinic

<p align="center">
  <img src="mcp_server.png" alt="Voice Agent MCP Server" width="800">
</p>

A **Vapi-powered AI voice receptionist** for Cure Clinic that handles patient calls, answers questions using a knowledge base, and manages appointments via n8n workflows.

## Features

- **Voice AI Calls**: Vapi handles natural conversations
- **Knowledge Base**: Clinic info (doctors, services, timings)
- **Appointment Booking**: Book new appointments via voice
- **Schedule Management**: Check availability, update, delete appointments
- **Patient Lookup**: Retrieve existing patient records
- **EOC Reports**: End-of-conversation summaries with recordings

## Integrations

| Tool | Purpose |
|------|---------|
| **Vapi** | Voice AI platform for calls |
| **n8n** | Workflow automation & MCP server |
| **Google Calendar** | Appointment scheduling |
| **Google Sheets** | Patient & appointment records |
| **Knowledge Base** | Clinic information (DOCX) |

## Workflows

| Workflow | Image | Function |
|----------|-------|----------|
| **MCP Server** | ![MCP](mcp_server.png) | Main voice agent orchestrator |
| **New Client** | ![New Client](new_client.png) | Create new patient records |
| **Book Event** | ![Book](book_event.png) | Create new appointments |
| **Check Availability** | ![Check](check_avaibility.png) | Verify slot availability |
| **Client Lookup** | ![Lookup](client_lookup.png) | Find patient records |
| **Lookup Appointment** | ![Lookup](lookup_event.png) | Find existing appointments |
| **Update Appointment** | ![Update](update_appointment.png) | Modify appointments |
| **Delete Appointment** | ![Delete](delete_appointment.png) | Cancel appointments |

## Knowledge Base

The voice agent is trained on `Cure Clinic Knowledge Base.docx` containing:

- **Clinic Info**: Address, contact, working hours
- **Doctors**: Specialties, availability, consultation fees
- **Services**: Treatments offered, procedures
- **Policies**: Cancellation, rescheduling rules
- **FAQs**: Common patient queries

**Usage:** Upload to Vapi's knowledge base section when configuring the assistant.

## Setup

### Prerequisites
- Vapi account with voice assistant configured
- n8n instance
- Google Calendar API
- Google Sheets API
- Supabase database

### Steps

1. **Import workflows** (in order):
   ```
   New Client CRM.json
   Client Lookup.json
   Check Avaibility.json
   Book Event.json
   Lookup Appointment.json
   Update Appointment.json
   Delete Appointment.json
   Hercules Receptionist EOC Report.json
   VR_MCPServer.json
   ```

2. **Configure Vapi Assistant**:
   - Create new assistant in Vapi dashboard
   - Upload `Cure Clinic Knowledge Base.docx` as knowledge base
   - Set webhook URL to n8n MCP Server endpoint
   - Configure functions: new_client, book_event, check_availability, client_lookup, etc.

3. **Configure n8n credentials**:
   - Google Calendar OAuth2
   - Google Sheets OAuth2
   - Vapi API key

4. **Create Google Sheets**:
   - **Clients**: Email, Name, Phone
   - **Appointments**: ID, Email, Appointment Type, Date, Notes
   - **EOC Logs**: Date, Summary, Outcome

5. **Set up Google Calendar**:
   - Create calendar for each doctor
   - Share access with service account

6. **Configure phone number** in Vapi and test

## Workflow Flow

```
Patient Calls
    ↓
[Vapi AI] → Natural conversation
    ↓
Intent detected (book/change/cancel/check)
    ↓
[MCP Server] → Routes to n8n workflow
    ↓
[Workflow executes] → Calendar/Sheets operations
    ↓
[Response] → Back to Vapi → Patient
    ↓
[EOC Report] → Logs conversation + recording URL
```

## Tech Stack

- **Vapi** - Voice AI platform
- **n8n** - Workflow automation
- **Google Calendar** - Scheduling
- **Google Sheets** - Data storage
- **MCP (Model Context Protocol)** - Tool calling framework

## Performance

- **Response Time**: <3 seconds per query
- **Booking Success Rate**: 95%+
- **24/7 Availability**: Automated handling

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Vapi not responding | Check webhook URL & n8n active status |
| Calendar conflicts | Verify timezone settings match |
| Knowledge base errors | Re-upload DOCX to Vapi |
| MCP timeout | Increase n8n execution timeout |

## License

MIT License
