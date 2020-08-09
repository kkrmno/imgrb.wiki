[[images/mandelbrot.png]]

Image objects can contain values that are not necessarily possible to save in one of the supported formats. This can be useful for intermediate processing, which in the end results in values that _can_ be stored using a supported format (e.g. png). One example is complex-valued images. For example, we can fill an image with complex numbers sampled from the complex plane:

```ruby
width = 200
height = 140
ratio = width.to_f / height.to_f

complex_img = Imgrb::Image.new(width, height, 0).collect_to_image_with_coord do
    |_, x, y|
    x_rescaled = (x.to_f / width) * 2.5
    y_rescaled = (y.to_f / height) * 2.5
    x_rescaled *= ratio
    Complex(x_rescaled, y_rescaled)
end
```

We can translate and scale these values in the following manner:

```ruby
#Update the complex-valued image so that the element in the center
#takes the complex value +center+ after scaling all the values by
#multiplying with the real-valued number +zoom+
def update_complex(complex, center, zoom, img_width, img_height)
  complex *= zoom
  current_center = complex.get_pixel(img_width/2, img_height/2)
  complex -= current_center - center
end
```

The Mandelbrot set can be visualized by making use of this complex-valued image iteratively:

```ruby
def iterate_mandelbrot(complex_img, max_iter, threshold)
  z = Imgrb::Image.new(complex_img.width, complex_img.height, 0)
  escaped_image = Imgrb::Image.new(complex_img.width, complex_img.height, 0)

  max_iter.times do
    z = z**2 + complex_img

    #Handle escaping points. The earlier a point escapes, the brighter it is visualized
    escaped_image = escaped_image.collect_to_image_with_coord do |pxl, x, y|
      z_abs = z[y,x].abs

      #Since z can contain Float::INFINITY after many operations, z**2 may result in Float::NAN:s 
      if z_abs.nan? || z_abs > threshold
        pxl+1
      else
        pxl
      end
    end

  end

  escaped_image
end
```

Using the ```update_complex``` method we can zoom in on a particular part of the Mandelbrot set:

```ruby
center = Complex(-0.7756837, 0.136467)
num_iterations = 70
threshold = 100

complex_img_updated = update_complex(complex_img, center, 1, width, height)

img = iterate_mandelbrot(complex_img_updated, num_iterations, threshold)
img = (img.rescale*255).round
```

In the following piece of code we continue to zoom in by multiplying with smaller and smaller zoom-values. The resulting images are pushed as frames of an animated png.

```ruby
num_frames = 30
zoom_factor = 0.5

(num_frames-1).times do |i|
  coeff = i+1
  complex_img_updated = update_complex(complex_img, center, zoom_factor**coeff,
                                       width, height)

  img_i = iterate_mandelbrot(complex_img_updated, num_iterations+coeff*10,
                             threshold)
  img_i = (img_i.rescale*255).round
  if i < num_frames - 2
    img.push_frame(img_i, 0, 0, 1, 5)
  else
    img.push_frame(img_i, 0, 0, 5, 1)
  end
end

img.add_comment("Animated Mandelbrot set centered at #{center}.")
img.save("mandelbrot.png")
```
The resulting animation can be seen above.