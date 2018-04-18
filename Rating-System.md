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
Css is used to set the background star image of the radio buttons to grey and repeat.
When hovered over the yellow star image is set as the background image.
```css
.rating > label{
        position: relative;
        display: block;
        float: right;
        background: url('../Images/star-off-big.png');
        background-size: 30px 30px;
    }
    .rating > label:before{
        display: block;
        opacity: 0;
        content: '';
        width: 30px;
        height: 30px;
        background: url('../Images/star-on-big.png');
        background-size: 30px 30px;
        transition: opacity 0.2s linear;
    }
    .rating > label:hover:before,
    .rating > label:hover ~ label:before,
    .rating:not(:hover) > :checked ~ label:before{
        opacity: 1;
    }
```
when the user clicks on the star the settings are fixed so the user can submit to the database.
When the submit button is clicked the value of the radio button is set and updated to the database.

```PHP
//Check if The rate venue form has been submitted
    if (isset($_POST['rateVenue'])) {
        //Get the value of the radio button selected and store it in this variable.
        $rating = $_POST['ratings']; 

       //Getting this value from the top sql query line 15
        $venueid = $row['venueId'];
        //query to check for previous votes of the same event.
        $query5 = "select userId from ratings where userId= $userId and id = $venueid and eventId = $eventId";
        $result5 = mysqli_query($conn, $query5) or die(mysqli_error($conn));
        $num_rows1 = mysqli_num_rows($result5);
       //if the number of returned rows are 1 or more the votre has already benn cast
        if ($num_rows1 > 0) {
            echo '<script>alert("You have already voted for this venue");</script>';
        } else {
            //insert the rating to the rating table with the venueId and  user ID.
        $query = "insert into ratings(id,rating,userId,eventId) values($venueid,$rating,$userId,$eventId)";
        
        $result = mysqli_query($conn, $query) or die(mysqli_error($conn));
        //get average rating from the table the as alias can be used to update the rating of the venue
        $query2 = "select round(avg(rating),2) as avg from ratings where id = $venueId";

        $result2 = mysqli_query($conn, $query2) or die(mysqli_error($conn));
        $row2 = $result2->fetch_assoc();
        //Get average value from the ratings table.
        $avg = $row2['avg'];
        //update the rating for the vunue.
        $query3 = "update venue set rating=$avg where id = $venueId";
        mysqli_query($conn, $query3) or die(mysqli_error($conn));
        }
```
