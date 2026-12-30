# Platform adapter boundary

The public Skill can be installed and used as a local capability package. A marketplace listing may provide discovery, installation, usage metering, or platform billing, but those platform-specific capabilities must be confirmed in the current provider documentation before being claimed.

This package therefore separates three cases:

1. **Platform-native paid asset**: use only the marketplace's documented creator, pricing, entitlement, and refund controls. Do not add a second payment page unless the platform permits it.
2. **External paid service**: the Skill calls the creator's HTTPS service. The service owns order creation, payment verification, entitlement, delivery, refund, and audit records.
3. **Free Skill with optional paid connector**: the Skill remains free; a customer separately authorizes a paid service. The paid boundary must be explicit in the listing and user experience.

Required private configuration:

- platform name and asset type;
- creator account and review status;
- product key and version;
- supported currency and price;
- checkout or platform billing reference;
- entitlement verification method;
- refund and dispute route;
- privacy, terms, and support URLs.

Current WorkBuddy public Skill documentation describes discovery, installation, upload, creation, usage/installation counts, and third-party risk notices. It does not, in the cited public page, specify a creator-facing Pay Skill order API, webhook contract, revenue share, or per-Skill customer checkout. Those fields remain `UNVERIFIED` until the platform owner provides them.
