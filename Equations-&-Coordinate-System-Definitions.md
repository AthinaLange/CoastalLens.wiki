# Coordinate System Definitions

Using a rotation North-East-Down (NED) coordinate system. <br/>
`+x` is looking offshore of the origin
`+y` is looking to the right of the origin
The shorenormal angle is defined CW from North.

The below example is for a US West Coast beach (where `+y` is pointing generally northward), similarly for a US East Coast beach `+y` would be pointing generally south.

![coordinate system](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/West_coast_coordinate_definition.png)

An example of the rectified grid:
Grid projected into Northings, Eastings versus the local coordinate frame (rotated to the shorenormal angle).
![rotated grid example](https://github.com/AthinaLange/UAV_automated_rectification/blob/main/docs/Grid_rotation.png)

```
tiledlayout(1,2)
nexttile()
H=tcolor(Products.Eastings, Products.Northings, squeeze(Products.Irgb_2d(1,:,:,:)));
xlabel('Eastings (m)')
ylabel('Northings (m)')
set(gca, 'FontSize', 20)
xticks([round(min(min(Products.Eastings))): 100: round(max(max(Products.Eastings)))])
yticks([round(min(min(Products.Northings))): 100: round(max(max(Products.Northings)))])
hold on
plot(x2, y2, 'g.', 'MarkerSize', 50)


nexttile()
H=tcolor(Products.localX, Products.localY, squeeze(Products.Irgb_2d(1,:,:,:)));
xlabel('Cross-shore Distance (m)')
ylabel('Along-shore Distance (m)')
set(gca, 'FontSize', 20)
hold on
plot(0, 0, 'g.', 'MarkerSize', 50)
xticks([round(min(min(Products.localX))): 100: round(max(max(Products.localX)))])
yticks([round(min(min(Products.localY))): 100: round(max(max(Products.localY)))])

if Products.angle > 180
    set(gca, 'XDir', 'reverse')
end
```