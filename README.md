# Website Source for Strathcona Power

https://strathconapower.ca

## Page Metadata

modified:
  used by the sitemap to update the "Last Change" date
hidden:
  if set to true, will not show on the sitemap. The top menu and footer links
  are controlled in `pelicanconf.py`

## Rate Data

Current electricity, natural gas, solar export, and partner rate card values are
defined in `rate_catalog.py`. Update a rate there; the individual rate pages and
the All Rates page use the same catalog during the Pelican build. Keep the
`rate_id` references in page metadata aligned with the catalog keys.
