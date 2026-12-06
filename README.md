<p align="center">
  <img src="logo.png" alt="Pocketsflow" width="96" height="96">
</p>

# Pocketsflow MCP server

Run a Pocketsflow seller account from any AI app. Pocketsflow's hosted MCP
server lets Claude, ChatGPT, Cursor, VS Code, Codex, Gemini CLI or any MCP
client create products, open checkouts, read orders, send email and manage
webhooks in plain words. 305 tools, OAuth sign-in, nothing to install.

```
https://www.pocketsflow.com/mcp
```

- Transport: Streamable HTTP (remote, hosted by Pocketsflow)
- Auth: OAuth 2.1 with PKCE. Connect, sign in to Pocketsflow, click **Allow access**. No API key to paste.
- Headless or CI: send an API key as an `Authorization: Bearer` header instead
- Docs: https://docs.pocketsflow.com/api-reference/mcp-server

This repository holds the listing files (this README, `server.json`, the
logo). The server itself runs at the URL above; there is no package to
install and no code to run.

## What is Pocketsflow

Pocketsflow is payment infrastructure for software and digital products: an
API, an SDK, webhooks and this MCP server, plus hosted checkout for SaaS, AI
apps, downloads, courses and memberships. Pocketsflow is the merchant of
record, so it handles payments, sales tax and VAT, fraud checks and
chargebacks. The Free plan has no monthly fee: 2% a sale plus card
processing at cost, itemized on every order.

## Connect your AI app

Every app uses the same URL. After you add it, sign in to Pocketsflow and
click **Allow access**. Pocketsflow creates a key named `MCP: <app>` in the
mode your dashboard is in (switch to test mode first for a sandbox).

### Claude (web, desktop, phone)

**Customize → Connectors → + → Add custom connector**

- Name: `Pocketsflow`
- URL: `https://www.pocketsflow.com/mcp`
- Leave the advanced OAuth settings empty, click **Connect**, sign in, click **Allow access**.

Claude's free plan includes one custom connector.

### ChatGPT

1. On chatgpt.com, open **Settings → Security and login** and turn on **Developer mode**.
2. In Settings, create an app (under **Apps**, sometimes called Plugins): name it `Pocketsflow`, URL `https://www.pocketsflow.com/mcp`, authentication OAuth.
3. Sign in to Pocketsflow and click **Allow access**.
4. In a chat, choose **Developer mode** from the **+** menu and switch Pocketsflow on.

### Claude Code

```bash
claude mcp add --transport http pocketsflow https://www.pocketsflow.com/mcp
```

Then run `/mcp` inside Claude Code, pick `pocketsflow` and choose
**Authenticate**.

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "pocketsflow": {
      "url": "https://www.pocketsflow.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "pocketsflow": {
      "type": "http",
      "url": "https://www.pocketsflow.com/mcp"
    }
  }
}
```

### Codex

```bash
codex mcp add pocketsflow --url https://www.pocketsflow.com/mcp
codex mcp login pocketsflow
```

### Gemini CLI

```bash
gemini mcp add --transport http pocketsflow https://www.pocketsflow.com/mcp
```

Then run `/mcp auth pocketsflow` inside Gemini CLI.

### Any other MCP client

Any client that supports remote servers with OAuth only needs the URL:

```json
{
  "mcpServers": {
    "pocketsflow": {
      "url": "https://www.pocketsflow.com/mcp"
    }
  }
}
```

### Headless or CI (API key)

With no browser to sign in from, create a key under **Developers → API
keys** in the dashboard and send it as a header. Use a `pk_test_` key while
you build; a `pk_live_` key works on real data.

```bash
claude mcp add --transport http pocketsflow https://www.pocketsflow.com/mcp \
  --header "Authorization: Bearer pk_test_xxxxxxxxxxxxxxxxxxxxxxxx"
```

```json
{
  "mcpServers": {
    "pocketsflow": {
      "url": "https://www.pocketsflow.com/mcp",
      "headers": {
        "Authorization": "Bearer pk_test_xxxxxxxxxxxxxxxxxxxxxxxx"
      }
    }
  }
}
```

## Try it

- "List my last 10 orders."
- "Show today's sales summary."
- "Create a $29 product called Starter Kit as a draft."
- "Start a 20% launch discount on Starter Kit and give me the checkout link."
- "Show my payout balance."

## Tools

305 tools in 48 areas, named `verb_resource` (for example `list_orders`,
`create_product`). Every tool carries a title and read-only or destructive
hints, so your AI app asks before anything that cannot be undone.

| Area | Tools | Examples |
| --- | ---: | --- |
| Search | 1 | `search_store` |
| Products | 6 | `list_products`, `create_product`, `update_pricing` |
| Launch pricing | 14 | `create_flash_sale`, `set_product_price_steps`, `get_price_quote` |
| A/B tests | 7 | `create_ab_test`, `get_ab_test_results`, `declare_ab_test_winner` |
| Checkout | 3 | `create_checkout_session`, `get_abandoned_checkout_summary` |
| Checkout offers | 8 | `update_payment_plan`, `update_exit_offer`, `update_post_purchase_offer` |
| Upsells | 5 | `list_upsells`, `create_upsell` |
| Bundles and tiers | 7 | `list_bundles`, `update_tiered_discounts` |
| Discounts | 7 | `create_discount`, `generate_unique_codes` |
| Personal deadlines | 8 | `create_personal_deadline`, `get_personal_deadline_link` |
| Sales funnels | 7 | `create_funnel`, `get_funnel_stats` |
| Orders and customers | 6 | `list_orders`, `get_order`, `list_customers` |
| Payments and subscribers | 4 | `list_payments`, `list_subscription_customers` |
| Payouts (read only) | 4 | `get_payout_status`, `get_payout_balance`, `list_payouts` |
| Customer CRM | 5 | `list_best_customers`, `add_customer_note`, `set_customer_tags` |
| Refunds | 4 | `list_refunds`, `list_refund_policies`, `create_refund` |
| Drops and delivery | 9 | `update_limited_drop`, `update_pdf_stamping`, `reset_order_downloads` |
| License keys | 6 | `list_license_keys`, `disable_license_key`, `import_license_keys` |
| Courses | 7 | `update_course_settings`, `upsert_course_quiz`, `verify_certificate` |
| Subscriptions | 6 | `create_subscription_offer`, `cancel_subscription`, `pause_subscription` |
| Usage billing | 4 | `update_usage_pricing`, `report_usage`, `update_subscription_seats` |
| Subscription retention | 9 | `list_at_risk_subscriptions`, `update_retention_offer` |
| Memberships and communities | 17 | `create_membership`, `create_member_post`, `moderate_community_thread` |
| Reviews and testimonials | 6 | `list_reviews`, `moderate_testimonial` |
| Attribution survey | 3 | `update_attribution_survey`, `get_attribution_report` |
| Loyalty and store credit | 6 | `update_loyalty_settings`, `adjust_loyalty_points` |
| Affiliate tiers | 6 | `update_affiliate_tiers`, `list_affiliate_bonuses` |
| Tracked links | 4 | `create_tracked_link`, `get_tracked_link_stats` |
| Revenue splits | 9 | `create_revenue_split`, `get_revenue_split_earnings` |
| Newsletters | 10 | `create_post`, `send_post`, `send_email`, `list_subscribers` |
| Resends and subject tests | 5 | `resend_to_non_openers`, `start_subject_test` |
| Paid newsletter | 5 | `update_paid_newsletter`, `get_newsletter_stats` |
| Segments | 5 | `create_segment`, `preview_segment` |
| Signup forms | 5 | `create_signup_form`, `update_signup_form` |
| Link in Bio | 3 | `get_creator_page`, `update_creator_page` |
| Analytics | 8 | `get_analytics_summary`, `get_sales_funnel`, `get_mrr` |
| Weekly report | 3 | `get_weekly_report`, `update_weekly_report_settings` |
| Google Sheets sync | 7 | `connect_google_sheets`, `sync_sheets_now` |
| Webhooks | 6 | `create_webhook`, `test_webhook` |
| Migrations | 12 | `create_import_job`, `dry_run_import_job`, `start_import_job` |
| Team | 10 | `invite_team_member`, `update_team_member` |
| Partners | 6 | `become_partner`, `get_partner_stats` |
| Referrals and recommendations | 7 | `get_creator_referral_stats`, `update_recommendations` |
| Agencies | 10 | `create_agency`, `list_agency_clients`, `invite_agency` |
| Penny decisions | 2 | `penny_decide`, `penny_usage` |
| Creator services | 7 | `get_account_manager`, `create_dispute_help_request` |
| Plans | 3 | `get_entitlements`, `get_plan`, `list_plans` |
| Account | 3 | `get_account`, `update_selling_profile` |

`create_refund`, `get_refund` and `list_refund_policies` manage refund
policies; `list_refunds` lists refunded orders. Payment refunds are issued
from the Pocketsflow dashboard. The full list with descriptions is in the
[MCP server reference](https://docs.pocketsflow.com/api-reference/mcp-server).

## Security

- OAuth 2.1 with PKCE `S256`, dynamic client registration and Client ID Metadata Documents.
- Access tokens last one hour; refresh tokens rotate on every use.
- Every connection is a key named `MCP: <app>` under **Developers → API keys**. Delete it to disconnect that app at once.
- A test mode connection never touches real money.
- Every change your AI makes shows up in your dashboard.

OAuth metadata:

- Protected resource: `https://www.pocketsflow.com/.well-known/oauth-protected-resource`
- Authorization server: `https://api.pocketsflow.com/.well-known/oauth-authorization-server`

## Links

- Website: https://www.pocketsflow.com
- Setup for each AI app: https://www.pocketsflow.com/mcp and https://www.pocketsflow.com/ai
- MCP docs: https://docs.pocketsflow.com/api-reference/mcp-server
- Setup guide: https://docs.pocketsflow.com/ai-tools/mcp
- REST API reference: https://api.pocketsflow.com/docs
- SDK: https://www.npmjs.com/package/pocketsflow
- Privacy: https://www.pocketsflow.com/privacy
- Terms: https://www.pocketsflow.com/terms
- Support: https://www.pocketsflow.com/support

Pocketsflow is not PocketFlow, the open-source LLM framework.
