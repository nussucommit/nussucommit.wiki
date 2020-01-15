The Management Committee page is a special page that is auto-generated from the `_data/management-committee.yml` file and uses the `management-committee` layout.

The actual page file is stored in the `pages` folder. That file should not be edited unless changing the management committee number in the page's header.

## Data file
Here is a snippet of the data file:
```
# Vice Chairperson
- members:
  - name: Tan Foo Bar
    title: Vice Chairperson
    faculty: School of Computing
    year: 2
    image: foobar.jpg
  - name: Fernando Clarkson
    title: Vice Chairperson
    faculty: Faculty of Engineering
    year: 3
    image: fernando.jpg
```

Each row in the management committee page is stored in a list variable called `members`. In our case, each appointment should be placed in a single `members` variables so that they can be placed in the same row.

Each member should have the following attributes:

| Attribute | Description                                 | Text style     |
| --------- | ------------------------------------------- | -------------- |
| `name`    | The name of the Management Committee member | Large and bold |
| `title`   | The name of the appointment                 | Bold           |
| `faculty` | The faculty that the member belongs to      | Normal         |
| `year`    | The year of study that the member is in     | Normal         |
| `image`   | The image of the member to use _(optional)_ | None           |

For the `image` attribute, the value is the name of the file that is located in the `images/mc` folder. The file name should also include the file extension (i.e. `fernando.jpg` instead of just `fernando`). However, this attribute is optional and the image part will just be blank.

## Changing the formatting
If for some reason you would like to change the formatting of the page, you may do so using the `management-committee` layout file in the `_layouts` folder. The layout is based on the `simple-page` layout.