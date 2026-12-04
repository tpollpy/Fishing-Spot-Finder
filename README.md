# Fishing Spot Finder

A Drafter website for CISC108 that helps fishermen find the closest
fishing spot for the fish they want. Enter a Delaware ZIP code, pick a
fish type, and choose whether you only want public spots. The site lists
spots within 25 miles (closest first) with a Google Maps link, and you
can save spots to a favorites list.

- **Deployed website:** (https://tpollpy.github.io/Fishing-Spot-Finder/)
- **UPDATED Video walkthrough:** https://drive.google.com/file/d/1gk1BXT4ekUVMTyHQyHA2C2jJfMoLAfBt/view?usp=drive_link
- **Planning documents:** `Pick_a_Problem.pdf`, `Design.pdf`


## Pages
1. Home (`index`) - ZIP code TextBox, fish type SelectBox, public access CheckBox
2. Results (`show_results`) - nearby spots sorted by distance
3. Spot Details (`spot_details`) - fish, public access, Google Maps link
4. Favorites (`favorites`) - saved spots
5. No Results (`no_results`) - unknown ZIP or nothing nearby

Other routes: `save_favorite`, `reset_search`

## State
- `zip_code: str` - ZIP code from the last search
- `fish_type: str` - fish type from the last search
- `spots: list[FishingSpot]` - matching spots, rebuilt each search
- `favorites: list[FishingSpot]` - spots the user saved
- `selected_spot: str` - name of the spot being viewed
