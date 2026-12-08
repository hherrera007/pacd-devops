# External API Product Cache

This demo creates a public Lambda Function URL that calls one external product API with `requests`, filters products by category, and caches the category result in S3.

## Resources

- Lambda Function URL: `ExternalApiEnrichmentFunctionUrl`
- Lambda: `external-api-enrichment`
- S3 bucket: configured by `EXTERNAL_API_BUCKET_NAME`

The Lambda is intentionally outside the VPC so it can call public internet APIs without a NAT Gateway.

## Request

```bash
curl "<ExternalApiEnrichmentFunctionUrl>?category=smartphones"
```

## Dashboard

Open the static dashboard at:

```text
examples/external-api-enrichment-dashboard/index.html
```

Paste the deployed `ExternalApiEnrichmentFunctionUrl`, select a category, and load products. The first request for a category writes one JSON cache file to S3; repeated requests for the same category read that S3 file instead of calling the API again.

## Storage

The Lambda writes JSON files under:

```text
s3://<EXTERNAL_API_BUCKET_NAME>/external-api-enrichment/category-cache/dummyjson/
```

Each file includes:

- selected category
- source API URL
- source error, if the API failed
- product count
- filtered products

The cache key is based on the requested category, so a repeated category request returns the existing S3 object.

The dashboard sends DummyJSON category slugs, such as `smartphones`, `laptops`, and `beauty`. Matching is exact and case-insensitive. The Lambda requests all products with `limit=0`, then returns up to 10 matching products. Image arrays support the carousel, with `thumbnail` as a fallback. See [DummyJSON documentation](https://dummyjson.com/docs/products).

The `dummyjson/` cache prefix avoids reusing data from the previous provider. Existing cache files are not deleted. Repeated category requests reuse this cache without an expiry; delete the category cache object to refresh it.

## Configuration

Set these values in `.env`:

```text
EXTERNAL_API_BUCKET_NAME=<GLOBALLY_UNIQUE_EXTERNAL_API_BUCKET_NAME>
PRODUCTS_API_URL=https://dummyjson.com/products?limit=0
```

S3 bucket names must be globally unique across all AWS accounts.

## CORS

The dashboard uses `GET ?category=smartphones` without a request body. The Lambda Function URL allows GET and handles CORS for the browser dashboard. The Lambda response only returns `Content-Type` to avoid duplicate `Access-Control-Allow-Origin` headers. Deploy the CDK and Lambda changes together to apply this request contract.
