# The Difference
## Bugs/TODOs
- normalize DB schema (e.g. make appropriate columns non-nullabe)
- customer tags are broken up by spaces

## Creds
| Service | Login |
| - | - |
| ZD | bea@thedifference.co, tech+zendeskagent@thedifference.co |
| the-difference.heroku.com | tech@thedifference.co |
| the-difference.herokuapp.com/admin | bea@thedifference.co |
| Stripe | ??? |

## TD API <- Zendesk API
### Inbound URLS
- https://the-difference-api.herokuapp.com/api/webhook/zendesk/

### Setting up Zendesk webhooks
https://support.zendesk.com/hc/en-us/articles/204890268-Creating-webhooks-with-the-HTTP-target
- Go to: https://thedifference.zendesk.com/agent/admin/extensions
- Click _"add target"_
- Select _"HTTP target"_
- Set _URL_ to https://the-difference-api.herokuapp.com/api/webhook/zendesk/
- Set _Method_ to `PATCH`
- Set _Content type_ to `JSON`
- Create a trigger: https://thedifference.zendesk.com/rules/new?filter=trigger
- Set _title_ to _Notify TD API when ticket marked solved_
- Add the condition `Ticket: Status` + `is` + `Solved`
- Add the action `Notifications: Notify target` and select the target created above.
- Add _JSON body_:
```json
{
  "ticket_id": "{{ticket.id}}",
  "user_pk": "{{ticket.requester.external_id}}"
}
```

## TD API -> Zendesk API
### Docs
https://developer.zendesk.com/rest_api/docs/
### API env vars
| Env Var | Value |
| - | - |
| ZENDESK_API_BASE_URL  | https://thedifference.zendesk.com/api/v2/ |
| ZENDESK_FIND_USER_URL | https://thedifference.zendesk.com/api/v2/users/search.json?query= |
| ZENDESK_REQUEST_URL | https://thedifference.zendesk.com/api/v2/requests.json |
| ZENDESK_TICKET_URL | https://thedifference.zendesk.com/agent/tickets/ |

### Setting up Zendesk API access
- Enable Password Access and Token Access on https://thedifference.zendesk.com/agent/admin/api/settings
- Set new ZENDESK_AGENT_LOGIN, ZENDESK_AGENT_PASSWORD, ZENDESK_API_TOKEN in *Config Vars* on https://dashboard.heroku.com/apps/the-difference-api/settings
- Add a user field on https://thedifference.zendesk.com/agent/admin/user_fields
  - Type: Numeric
  - Field title: `credits`
  - Field key: `credits`
  - Field description: `Number of available call credits.`

## App flow
[[assets/TD_flow.png]]  
Product deck:
https://docs.google.com/presentation/d/1VljhTCKUpLL8vobb76pnJOXs1Gaa5Lj9deubQcWBMWc/edit?ts=5cf01ce9#slide=id.g556ac5b81e_0_166

## Testing
### Running frontend locally
```bash
# brew install angular
npm install -g npm
npm install -g @angular/cli
npm install
ng build
ng serve
# Navigate browser to http://localhost:4200
```

### Testing Stripe integration
- Set stripe to test mode by changing Heroku config var `STRIPE_LIVE_MODE` to `False` (https://dashboard.heroku.com/apps/the-difference-api/settings)
- Checkout the branch `ak/stripe_test_key` of the frontend (`the-difference-frontend`) and then [run it locally](#running-frontend-locally)
- Use fake stripe credit card # `4242 4242 4242 4242`

### Testing Resources
- https://stripe.com/docs/testing

## NOTES
### ZendeskHelper calls
```python
zendesk_helper = ZendeskHelper()

# GET https://thedifference.zendesk.com/api/v2/tickets/{ticket_id}/comments.json
zendesk_helper.get_voice_comment_from_ticket(ticket_id)

# POST https://thedifference.zendesk.com/api/v2/users.json {}
zendesk_helper.create_profile(self)

# PUT https://thedifference.zendesk.com/api/v2/users/{user.zendesk_id}.json
zendesk_helper.update_profile(self / client / user)

# GET https://thedifference.zendesk.com/api/v2/users/search.json?query={email}
zendesk_helper.check_if_user_exists(self.initial_data.get('email') / request.data['email'])

# GET https://thedifference.zendesk.com/api/v2/users/{user.zendesk_id}.json
zendesk_helper.get_zendesk_profile_data(user)

# POST https://thedifference.zendesk.com/api/v2/requests.json
zendesk_helper.create_callback_request(user)

# GET https://thedifference.zendesk.com/api/v2/users/{user.zendesk_id}/tickets/requested.json?sort_order=desc
# DELETE https://thedifference.zendesk.com/api/v2/tickets/{recent_ticket_id}.json
zendesk_helper.cancel_callback_request(user)

# POST https://thedifference.zendesk.com/api/v2/requests.json
zendesk_helper.create_invoice_request(user, requested_id)
```
