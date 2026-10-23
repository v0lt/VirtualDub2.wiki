В VirtualDub 1.7.0 в файле pixmap.h появился список используемых пиксельных форматов.

	enum VDPixmapFormat {
		kPixFormat_Null,
		kPixFormat_Pal1,
		kPixFormat_Pal2,
		kPixFormat_Pal4,
		kPixFormat_Pal8,
		kPixFormat_XRGB1555,
		kPixFormat_RGB565,
		kPixFormat_RGB888,
		kPixFormat_XRGB8888,
		kPixFormat_Y8,
		kPixFormat_YUV422_UYVY,
		kPixFormat_YUV422_YUYV,
		kPixFormat_YUV444_XVYU,		// The reason for the strange VYU ordering is to make it easier to convert to UYVY/YUY2.
		kPixFormat_YUV444_Planar,
		kPixFormat_YUV422_Planar,
		kPixFormat_YUV420_Planar,
		kPixFormat_YUV411_Planar,
		kPixFormat_YUV410_Planar,
		kPixFormat_Max_Standard
	};

И в 1.7.2 появился немного урезанный список для плагинов в vdinputdriver.h (в версии 1.8.1 он перемещен в vdplugin.h).

	enum VDXPixmapFormat {
		kPixFormat_Null				= 0,
		kPixFormat_XRGB1555			= 5,
		kPixFormat_RGB565			= 6,
		kPixFormat_RGB888			= 7,
		kPixFormat_XRGB8888			= 8,
		kPixFormat_Y8				= 9,
		kPixFormat_YUV422_UYVY		= 10,
		kPixFormat_YUV422_YUYV		= 11,
		kPixFormat_YUV444_Planar	= 13,
		kPixFormat_YUV422_Planar	= 14,
		kPixFormat_YUV420_Planar	= 15,
		kPixFormat_YUV411_Planar	= 16,
		kPixFormat_YUV410_Planar	= 17
	};

В целом этот набор закрывает основные потребности по работе с видео 8-бит на компоненту. Когда-то этого было достаточно, но даже тогда были нюансы. Поэтому в 1.9.4 для внутренних декодеров добавляются форматы для работы с MPEG-1, MotionJPEG и другие.

		kPixFormat_YUV422_Planar_Centered,	// MPEG-1/MJPEG chroma alignment
		kPixFormat_YUV420_Planar_Centered,	// MPEG-1/MJPEG chroma alignment
		kPixFormat_YUV422_Planar_16F,
		kPixFormat_YUV422_V210,
		kPixFormat_YUV422_UYVY_709,			// Also known as HDYC.
		kPixFormat_YUV420_NV12,

Для внешних плагинов эти форматы не были доступны, зато добавились форматы DXVA.

		kPixFormat_VDXA_RGB			= 0x10001,
		kPixFormat_VDXA_YUV			= 0x10002

Тут уже видна проблема. Для форматов YUV422_UYVY, YUV422_Planar и YUV420_Planar	появились их аналоги в плане размещения в памяти. Отличия форматов проявлялись, например, во время преобразования в RGB.

С приходом HD стал широко использоваться стандарт BT.709, который отличается работой с цветом по сравнению с предыдущим стандартом BT.601. Также вспомнили о видео с полным диапазоном и интерлейсе. В итоге в версии 1.10.4 было добавлено много форматов.
Список новых форматов для плагинов:

		kPixFormat_YUV422_UYVY_709			= 22,
		kPixFormat_Y8_FR					= 24,
		kPixFormat_YUV422_YUYV_709			= 25,
		kPixFormat_YUV444_Planar_709		= 26,
		kPixFormat_YUV422_Planar_709		= 27,
		kPixFormat_YUV420_Planar_709		= 28,
		kPixFormat_YUV411_Planar_709		= 29,
		kPixFormat_YUV410_Planar_709		= 30,
		kPixFormat_YUV422_UYVY_FR			= 31,
		kPixFormat_YUV422_YUYV_FR			= 32,
		kPixFormat_YUV444_Planar_FR			= 33,
		kPixFormat_YUV422_Planar_FR			= 34,
		kPixFormat_YUV420_Planar_FR			= 35,
		kPixFormat_YUV411_Planar_FR			= 36,
		kPixFormat_YUV410_Planar_FR			= 37,
		kPixFormat_YUV422_UYVY_709_FR		= 38,
		kPixFormat_YUV422_YUYV_709_FR		= 39,
		kPixFormat_YUV444_Planar_709_FR		= 40,
		kPixFormat_YUV422_Planar_709_FR		= 41,
		kPixFormat_YUV420_Planar_709_FR		= 42,
		kPixFormat_YUV411_Planar_709_FR		= 43,
		kPixFormat_YUV410_Planar_709_FR		= 44,
		kPixFormat_YUV420i_Planar			= 45,
		kPixFormat_YUV420i_Planar_FR		= 46,
		kPixFormat_YUV420i_Planar_709		= 47,
		kPixFormat_YUV420i_Planar_709_FR	= 48,
		kPixFormat_YUV420it_Planar			= 49,
		kPixFormat_YUV420it_Planar_FR		= 50,
		kPixFormat_YUV420it_Planar_709		= 51,
		kPixFormat_YUV420it_Planar_709_FR	= 52,
		kPixFormat_YUV420ib_Planar			= 53,
		kPixFormat_YUV420ib_Planar_FR		= 54,
		kPixFormat_YUV420ib_Planar_709		= 55,
		kPixFormat_YUV420ib_Planar_709_FR	= 56,

Сейчас понятно, что решение неудачное. Правильнее было ввести дополнительные параметры для базовых форматов (стандарт, диапазон, интерлейс). Но пришлось бы переписывать SDK и всю внутреннюю логику. На это нужно много времени и сил, но к этому времени Avery Lee подустал от проекта.

В общем имеем, что имеем. И через некоторое время появляется новый проект VirtualDub FilterMod, который помере развития был переименован в VirtualDub2. И мы получили новые форматы.

		kPixFormat_YUV422_V210				= 21,

		kPixFormat_YUV420_NV12				= 23,

		kPixFormat_XRGB64			= 57,
		kPixFormat_YUV444_Planar16	= 58,
		kPixFormat_YUV422_Planar16	= 59,
		kPixFormat_YUV420_Planar16	= 60,
		kPixFormat_Y16				= 61,
		kPixFormat_YUV444_Y416	= 62,
		kPixFormat_YUV444_V410	= 63,
		kPixFormat_YUV444_Y410	= 64,
		kPixFormat_R210			= 65,
		kPixFormat_R10K			= 66,
		kPixFormat_YUV444_V308	= 67,
		kPixFormat_YUV422_P210	= 68,
		kPixFormat_YUV420_P010	= 69,
		kPixFormat_YUV422_P216	= 70,
		kPixFormat_YUV420_P016	= 71,

		kPixFormat_YUV444_Alpha_Planar = 72,
		kPixFormat_YUV422_Alpha_Planar = 73,
		kPixFormat_YUV420_Alpha_Planar = 74,
		kPixFormat_YUV444_Alpha_Planar16 = 75,
		kPixFormat_YUV422_Alpha_Planar16 = 76,
		kPixFormat_YUV420_Alpha_Planar16 = 77,

		kPixFormat_YUV422_YU64 = 78,
		kPixFormat_B64A = 79,

		kPixFormat_RGB_Planar = 80,
		kPixFormat_RGB_Planar16 = 81,
		kPixFormat_RGB_Planar32F = 82,
		kPixFormat_RGBA_Planar = 83,
		kPixFormat_RGBA_Planar16 = 84,
		kPixFormat_RGBA_Planar32F = 85,

Изменения:
* Форматы v210 и NV12 стали доступны для плагинов.
* Добавилены форматы с 10 и 16 битами на компоненту.
* Добавлены форматы с альфа-каналом.
* Добавлены планарные форматы RGB.
* Добавлены форматы RGB, которые используют числа с плавающей точкой.

Но самое главное произошло следующее. Вместо приписок _709 и _FR у форматов появились параметры.

	enum ColorSpaceMode {
		kColorSpaceMode_None,
		kColorSpaceMode_601,
		kColorSpaceMode_709,
		kColorSpaceModeCount
	};

	enum ColorRangeMode {
		kColorRangeMode_None,
		kColorRangeMode_Limited,
		kColorRangeMode_Full,
		kColorRangeModeCount
	};