![New in iOS 13](https://github.com/janodev/BoardSpike/raw/master/Wiki/collections-ios13new.png)

There are two big news for collection views in iOS 13:
- Compositional layout. A novel declarative way of creating collection view layouts. Unlike custom layouts it is extremely simple. This was presented in session #215 [Advances in Collection View Layout](https://developer.apple.com/videos/play/wwdc2019/215/) –it’s a good idea to watch it.
- [Diffable Datasources](https://github.com/j4n0/Bikini/wiki/Diffable-Datasource). A datasource that calculates the difference between two collections. This enables safe and concise updates, with smooth animations. 

**Content in this page**
  - [What is a Compositional Layout?](#what-is-a-compositional-layout)
  - [Example Layouts](#example-layouts)
    - [List](#list)
    - [Grid](#grid)
    - [Mixed Sections](#mixed-sections)
  - [Orthogonal scrolling](#orthogonal-scrolling)
  - [Nesting](#nesting)
  - [View Types](#view-types)
    - [Cells](#cells)
    - [Supplementary items](#supplementary-items)
      - [NSCollectionLayoutSupplementaryItem](#nscollectionlayoutsupplementaryitem)
      - [NSCollectionLayoutBoundarySupplementaryItem](#nscollectionlayoutboundarysupplementaryitem)
    - [Decoration items](#decoration-items)
  - [API](#uicollectionview-api)

## What is a Compositional Layout?

A **compositional layout** is a UICollectionViewLayout based on four elements, each of them contained in the next:
- Item. Your dequeued cell.
- Group. Item container.
- Section. Group container.
- Layout. Section container.

The item, group, and section specify its own size in a declarative manner. There are four kinds of sizes:

- absolute: points.
- estimated: when the size changes the layout is invalidated and rendered again.
- fractional height: a one per cent fraction of its container. For instance, 0.2 means 20% of the height.
- fractional width: same thing for width.

![Collection Layout](https://github.com/janodev/BoardSpike/raw/master/Wiki/NSCollectionLayoutSize.png)

## Example Layouts

### List

Let’s check an example that creates a typical table-like layout.

```swift
func createLayout() -> UICollectionViewLayout 
{
    // items will fill 100% of the group width and height
    let itemSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(1.0), heightDimension: .fractionalHeight(1.0))
    let item = NSCollectionLayoutItem(layoutSize: itemSize)
    
    // groups will fill the whole row (100% width), but only 44 points height
    let groupSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(1.0), heightDimension: .absolute(44))
    // each group has one item ([item])
    let group = NSCollectionLayoutGroup.horizontal(layoutSize: groupSize, subitems: [item])

    // and each section has one group
    let section = NSCollectionLayoutSection(group: group)

    return UICollectionViewCompositionalLayout(section: section)
}
```

This is the result. Each row is a section, which contains a group, which contains an item. The item is represented by a cell, which in this case has a number and a chevron to imitate table rows.

![Table Like Layout](https://github.com/janodev/BoardSpike/raw/master/Wiki/table-like-layout.png)

### Grid

To see how flexible this is, let’s change a line in the previous example:

```swift
let itemSize = NSCollectionLayoutSize(widthDimension:.fractionalWidth(0.2), heightDimension:.fractionalHeight(1.0))
```
![Grid Like Layout](https://github.com/janodev/BoardSpike/raw/master/Wiki/grid-like-layout.png)

### Mixed Sections

A surprising thing about Compositional Layout is that everything is done on a block of similar size. Now we’ll see the implementation of a complex layout.

![Mixed Sections Layout](https://github.com/janodev/BoardSpike/raw/master/Wiki/mixed-sections-layout.png)

The enum below represents three kinds of sections. Nothing special here.
```swift
enum SectionLayoutKind: Int, CaseIterable {
    
    case list, grid5, grid3
    
    var columnCount: Int {
        switch self {
        case .grid3: return 3
        case .grid5: return 5
        case .list: return 1
        }
    }
}
```
The layout itself uses an initializer which is called for each section, that’s why you get a sectionIndex.
```swift
let layout = UICollectionViewCompositionalLayout { 
    (sectionIndex: Int, layoutEnvironment: NSCollectionLayoutEnvironment) -> NSCollectionLayoutSection? in
    
    return ...
}
```

Let’s see it in full:
```swift
func createLayout() -> UICollectionViewLayout {
    
    let layout = UICollectionViewCompositionalLayout { (sectionIndex: Int,
        layoutEnvironment: NSCollectionLayoutEnvironment) -> NSCollectionLayoutSection? in

        // calculate a number of columns based on the section
        guard let sectionLayoutKind = SectionLayoutKind(rawValue: sectionIndex) else { return nil }
        let columns = sectionLayoutKind.columnCount

        // 100% of the group, but the group container will decide the width to fit the 'columns' number of items
        let itemSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(1.0), 
                                              heightDimension: .fractionalHeight(1.0))
        let item = NSCollectionLayoutItem(layoutSize: itemSize)
        item.contentInsets = NSDirectionalEdgeInsets(top: 2, leading: 2, bottom: 2, trailing: 2)

        let groupHeight = columns == 1 ?
            NSCollectionLayoutDimension.absolute(44) :        // 44 points
            NSCollectionLayoutDimension.fractionalWidth(0.2)  // 20% square
        let groupSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(1.0), heightDimension: groupHeight)
        
        // 'columns' items per row. This decides the widthDimension
        let group = NSCollectionLayoutGroup.horizontal(layoutSize: groupSize, subitem: item, count: columns)

        let section = NSCollectionLayoutSection(group: group)
        section.contentInsets = NSDirectionalEdgeInsets(top: 20, leading: 20, bottom: 20, trailing: 20)
        
        if sectionLayoutKind == .grid5 {
            // make the middle section scrollable
            section.orthogonalScrollingBehavior = .continuous
        }
        
        return section
    }
    return layout
}
```

It has new concepts like
- contentInsets: a border inside an element.
- orthogonalScrollingBehavior: adds the ability to scroll the section.

While this is complex, it implements a layout with vertical and horizontal scrolling, like the one we see in the App Store. Previously this was made with nested collection views, which was way more complex.

The best way to study collection layouts is to download the [example application](https://developer.apple.com/documentation/uikit/views_and_controls/collection_views/using_collection_view_compositional_layouts_and_diffable_data_sources) of the session [Advances in Collection View Layout](https://developer.apple.com/videos/play/wwdc2019/215/). It contains 18 layouts that you can try and read.

## Orthogonal scrolling

This was the property that added scrolling on the previous example.

```swift
section.orthogonalScrollingBehavior = .continuous
```

![Table Like Layout](https://github.com/janodev/BoardSpike/raw/master/Wiki/UICollectionLayoutSectionOrthogonalScrollingBehavior.png)

| orthogonalScrollingBehavior | |
|---|---|
| `continuous` | non stop scrolling. |
| `continuousGroupLeadingBoundary` | it loses speed and stops in the boundary of the group. |
| `groupPaging` | it scrolls one page. |
| `paging` | the size of the page is the size of the group. |
| `groupPagingCentered` | the size of the page is the size of the group and we center the group. |
| `none` | no scrolling. |

This creates an App Store like UI using just one collection view, instead nested collection views.

## Nesting

There is no limit to nesting depth.

To create nested groups, create a layout for each group, and then:
```swift
let nestedGroup = NSCollectionLayoutGroup.horizontal(
    layoutSize: NSCollectionLayoutSize(widthDimension: .fractionalWidth(1.0), heightDimension: .fractionalHeight(0.4)),
    subitems: [leadingItem, trailingGroup]
)
return NSCollectionLayoutSection(group: nestedGroup)
```
Look for `NestedGroupsViewController` in the session [example application](https://developer.apple.com/documentation/uikit/views_and_controls/collection_views/using_collection_view_compositional_layouts_and_diffable_data_sources) to see a working example.

## View Types

A compositional layout manages three view types:

- Cells
- Supplementary items
- Decoration items.

### Cells

The view you dequeue on the datasource.

### Supplementary items

#### NSCollectionLayoutSupplementaryItem

In compositional layout you can anchor content to an item or group.

![NSCollectionLayoutSupplementaryItem](https://github.com/janodev/BoardSpike/raw/master/Wiki/NSCollectionLayoutSupplementaryItem.png)

Let’s create a badge anchored to an item.

1. Register a view with an arbitrary badge identifier.

```swift
collectionView.register(BadgeSupplementaryView.self,
    forSupplementaryViewOfKind: ItemBadgeSupplementaryViewController.badgeElementKind,
    withReuseIdentifier: BadgeSupplementaryView.reuseIdentifier)
```

2. Provide a supplementaryViewProvider for the dataSource.

```swift
dataSource.supplementaryViewProvider = { 
[weak self] (collectionView: UICollectionView, kind: String, indexPath: IndexPath) -> UICollectionReusableView? in

    guard let self = self, let model = self.dataSource.itemIdentifier(for: indexPath) else { return nil }
    let hasBadgeCount = model.badgeCount > 0

    if let badgeView = collectionView.dequeueReusableSupplementaryView(ofKind: kind, withReuseIdentifier: BadgeSupplementaryView.reuseIdentifier, for: indexPath) as? BadgeSupplementaryView {

        badgeView.label.text = "\(model.badgeCount)"
        badgeView.isHidden = !hasBadgeCount

        return badgeView
    } else {
        fatalError("Cannot create new supplementary")
    }
}
```

3. Create the badge, and place it in the top right corner.

```swift
// the fractionalOffset moves 3 points to the right and above the top right corner
let badgeAnchor = NSCollectionLayoutAnchor(edges: [.top, .trailing], fractionalOffset: CGPoint(x: 0.3, y: -0.3))
let badgeSize = NSCollectionLayoutSize(widthDimension: .absolute(20), heightDimension: .absolute(20))
let badge = NSCollectionLayoutSupplementaryItem(
    layoutSize: badgeSize,
    elementKind: ItemBadgeSupplementaryViewController.badgeElementKind,
    containerAnchor: badgeAnchor)
```

4. Once created, add it to the definition of a regular item.

```swift
let itemSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(0.25), heightDimension: .fractionalHeight(1.0))
let item = NSCollectionLayoutItem(layoutSize: itemSize, supplementaryItems: [badge])
```

See the whole code in ItemBadgeSupplementaryViewController.swift in the [sample app](https://developer.apple.com/documentation/uikit/views_and_controls/collection_views/using_collection_view_compositional_layouts_and_diffable_data_sources), or [here](https://gist.github.com/janodev/be26c6e9fbd346f305d79c5d23fb6e47).

#### NSCollectionLayoutBoundarySupplementaryItem

Headers, and Footers are different than badges. They don’t overlap an item, they usually appear in their own section, and they are pinned. 

![NSCollectionLayoutBoundarySupplementaryItem](https://github.com/janodev/BoardSpike/raw/master/Wiki/NSCollectionLayoutBoundarySupplementaryItem.png)

To create a header and footer

- Register the view
- Provide a supplementaryViewProvider for the dataSource.
- Create NSCollectionLayoutBoundarySupplementaryItem for header and footer. Set the alignment parameter to .top and .bottom for header and footer.
- Set them in `section.boundarySupplementaryItems = [sectionHeader, sectionFooter]`

Note that

- Steps 3 and 4 are different from the way we created the badge in the previous section. See the whole code in file PinnedSectionHeaderFooterViewController.swift of the [sample app](https://developer.apple.com/documentation/uikit/views_and_controls/collection_views/using_collection_view_compositional_layouts_and_diffable_data_sources) or [here](https://gist.github.com/janodev/ca4d2321414e3f976d3d0b70dbf3f4ee).
- I set the height as `.estimated(44)`. This will automatically invalidate and re-render the layout as it grows.

### Decoration items

This is a decoration view to provide a card like appearance. It adds a background view with rounded corners.

```swift
// Section Background Decoration Views
let background = NSCollectionLayoutDecorationItem.background(elementKind: "background")
section.decorationItems = [background]

// Register our decoration view with the layout
layout.register(MyCoolDecorationView.self, forDecorationViewOfKind: "background")
```

```swift
class SectionBackgroundDecorationView: UICollectionReusableView 
{
    override init(frame: CGRect) {
        super.init(frame: frame)
        backgroundColor = UIColor.lightGray.withAlphaComponent(0.5)
        layer.borderColor = UIColor.black.cgColor
        layer.borderWidth = 1
        layer.cornerRadius = 12
    }
    required init?(coder: NSCoder) {
        fatalError("not implemented")
    }
}
```
## UICollectionView API

This reads better if you open it on a dedicated screen.

![UICollectionView](https://github.com/janodev/BoardSpike/raw/master/Wiki/UICollectionView.png)