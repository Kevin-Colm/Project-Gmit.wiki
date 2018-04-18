# Rating System using radio buttons and css.

For the rating system we have a form with five radio buttons each having a value 1 to 5.
```html
<form method="post">
                <span class="ratings" >
                    <input id="ratings5" type="radio" name="ratings" value="5" >
                    <label for="ratings5">5</label>
                    <input id="ratings4" type="radio" name="ratings" value="4">
                    <label for="ratings4">4</label>
                    <input id="ratings3" type="radio" name="ratings" value="3">
                    <label for="ratings3">3</label>
                    <input id="ratings2" type="radio" name="ratings" value="2" >
                    <label for="ratings2">2</label>
                    <input id="ratings1" type="radio" name="ratings" value="1" checked>
                    <label for="ratings1">1</label>
                    <br/><br/>

                </span>

                <input type="submit" name="rateVenue" Value="Post Rating" />
            </form>
```
Css is used to set the background image of the radio buttons to grey and repeat.
When hovered over the grey star the yellow image is set as the background image.
when the user clicks on the star the settings are fixed so the user can submit to the database.
When the submit button is clicked the value of the radio button is set and updated to the database.
