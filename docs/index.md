# Today's Summary

Lakehouse is currently advertising **{{ site.data.rent.TotalListings }}** apartments with **{{ site.data.rent.AvailableNow }}** available for immediate occupancy. The vacancy rate is {{ site.data.rent.pctVacant }}%.

| Bedrooms | Available | Average Rent |
|:--------|:-------:|--------:|
| Studio  | {{ site.data.rent.StudioCount[0] }}   | ${{ site.data.rent.AvgRent_0BR }}   |
| One Bedroom  | {{ site.data.rent.1brCount }}   | ${{ site.data.rent.AvgRent_1BR }}   |
| One Bedroom + Den   | {{ site.data.rent.1brDenCount }}   | ${{ site.data.rent.AvgRent_1BRDen }}   |
| Two Bedroom   | {{ site.data.rent.2brCount }}   | ${{ site.data.rent.AvgRent_2BR }}   |
| Three Bedroom   | {{ site.data.rent.3brCount }}   | ${{ site.data.rent.AvgRent_3BR }}  |

Site content generated on {{ site.time }}.


{% assign rent = site.data.rent.first %}

| Bedrooms | Available | Average Rent |
|:----------|---------:|------------:|
| Studio | {{ rent.StudioCount }} | ${{ rent.AvgRent_0BR }} |
| One Bedroom | {{ rent["1brCount"] }} | ${{ rent.AvgRent_1BR }} |
| One Bedroom + Den | {{ rent["1brDenCount"] }} | ${{ rent.AvgRent_1BRDen }} |
| Two Bedroom | {{ rent["2brCount"] }} | ${{ rent.AvgRent_2BR }} |
| Three Bedroom | {{ rent["3brCount"] }} | ${{ rent.AvgRent_3BR }} |
