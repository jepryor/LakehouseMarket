{% assign rent = site.data.rent.first %}

# Today's Summary

Lakehouse is currently advertising **{{ rent.TotalListings }}** apartments with **{{ rent.AvailableNow }}** available for immediate occupancy. The vacancy rate is {{ rent.pctVacant }}%.

| Bedrooms | Available | Average Rent |
|:----------|---------:|------------:|
| Studio | {{ rent.StudioCount }} | ${{ rent.AvgRent_0BR }} |
| One Bedroom | {{ rent["1brCount"] }} | ${{ rent.AvgRent_1BR }} |
| One Bedroom + Den | {{ rent["1brDenCount"] }} | ${{ rent.AvgRent_1BRDen }} |
| Two Bedroom | {{ rent["2brCount"] }} | ${{ rent.AvgRent_2BR }} |
| Three Bedroom | {{ rent["3brCount"] }} | ${{ rent.AvgRent_3BR }} |

Site content generated on {{ site.time }} with data that was last refreshed on {{ rent.dataAsOf }}.

## Recipes

Browse the [recipe collection]({{ '/recipes/' | relative_url }}).
