'use client';

import React, { useCallback, useRef, useState } from 'react';
import type { LucideIcon } from 'lucide-react';
import {
  Bath,
  Bed,
  Check,
  ClipboardList,
  Copy,
  DollarSign,
  FileText,
  Home,
  Instagram,
  Loader2,
  Mail,
  Ruler,
  Sparkles,
  UploadCloud,
  X,
} from 'lucide-react';

// ---------------------------------------------------------------------------
// Types
// ---------------------------------------------------------------------------

type PropertyType =
  | 'Single Family'
  | 'Condo'
  | 'Townhouse'
  | 'Multi-Family'
  | 'Luxury Estate'
  | 'Land';

type ToneOption = 'luxury' | 'warm' | 'modern';

interface PropertyFormData {
  address: string;
  beds: string;
  baths: string;
  sqft: string;
  propertyType: PropertyType;
  price: string;
  highlights: string[];
  tone: ToneOption;
  images: File[];
}

interface GeneratedAssets {
  mlsDescription: string;
  socialPost: string;
  emailSubject: string;
  emailBody: string;
  flyerCopy: string;
}

type AssetTabKey = 'mls' | 'social' | 'email' | 'flyer';

// ---------------------------------------------------------------------------
// Static config
// ---------------------------------------------------------------------------

const PROPERTY_TYPES: PropertyType[] = [
  'Single Family',
  'Condo',
  'Townhouse',
  'Multi-Family',
  'Luxury Estate',
  'Land',
];

const TONE_OPTIONS: { value: ToneOption; label: string; description: string }[] = [
  { value: 'luxury', label: 'Luxury / Elegant', description: 'Sophisticated, aspirational language' },
  { value: 'warm', label: 'Warm / Family-Friendly', description: 'Inviting, community-focused tone' },
  { value: 'modern', label: 'Modern / Investor', description: 'Sharp, ROI-driven and efficient' },
];

const TAB_CONFIG: { key: AssetTabKey; label: string; icon: LucideIcon }[] = [
  { key: 'mls', label: 'MLS Description', icon: ClipboardList },
  { key: 'social', label: 'Social Post', icon: Instagram },
  { key: 'email', label: 'Email Blast', icon: Mail },
  { key: 'flyer', label: 'Flyer Copy', icon: FileText },
];

const INITIAL_FORM_DATA: PropertyFormData = {
  address: '',
  beds: '',
  baths: '',
  sqft: '',
  propertyType: 'Single Family',
  price: '',
  highlights: [],
  tone: 'luxury',
  images: [],
};

const inputClass =
  'w-full rounded-lg border border-neutral-300 bg-white px-3 py-2 text-sm text-neutral-900 placeholder:text-neutral-400 focus:border-indigo-500 focus:outline-none focus:ring-1 focus:ring-indigo-500';

// ---------------------------------------------------------------------------
// Helpers and mock generation logic
// ---------------------------------------------------------------------------

function joinWithAnd(items: string[]): string {
  if (items.length === 0) return '';
  if (items.length === 1) return items[0];
  if (items.length === 2) return `${items[0]} and ${items[1]}`;
  return `${items.slice(0, -1).join(', ')}, and ${items[items.length - 1]}`;
}

function capitalize(text: string): string {
  if (!text) return text;
  return text.charAt(0).toUpperCase() + text.slice(1);
}

function formatPrice(raw: string): string {
  const numeric = Number(raw.replace(/[^0-9.]/g, '')) || 0;
  return numeric > 0 ? `$${numeric.toLocaleString()}` : '$749,000';
}

function generateMockAssets(data: PropertyFormData): GeneratedAssets {
  const address = data.address.trim() || '123 Maple Street, Springfield';
  const beds = data.beds || '4';
  const baths = data.baths || '3';
  const sqft = data.sqft ? Number(data.sqft).toLocaleString() : '2,400';
  const price = data.price ? formatPrice(data.price) : '$749,000';
  const highlights =
    data.highlights.length > 0 ? data.highlights : ['updated kitchen', 'natural light', 'spacious backyard'];
  const highlightsText = joinWithAnd(highlights);
  const firstHighlight = highlights[0];

  const toneCopy = {
    luxury: {
      opener: `Welcome to an exceptional offering at ${address} — a residence where refined craftsmanship meets effortless sophistication.`,
      adjective: 'exquisite',
      closer: 'Schedule your private showing today and experience luxury living redefined.',
      emoji: '✨',
      hashtags: ['#LuxuryRealEstate', '#DreamHome', '#JustListed', '#EliteLiving', '#HighEndHomes'],
      emailSubject: `An Exclusive Opportunity Awaits at ${address}`,
      flyerHeadline: 'A RARE OFFERING OF REFINED LIVING',
    },
    warm: {
      opener: `Come home to ${address} — a place where everyday moments turn into cherished memories.`,
      adjective: 'charming',
      closer: "This is more than a house — it's the setting for your family's next chapter. Come see it for yourself!",
      emoji: '🏡',
      hashtags: ['#HomeSweetHome', '#JustListed', '#FamilyHome', '#NewListing', '#WelcomeHome'],
      emailSubject: `You'll Love Coming Home to ${address}`,
      flyerHeadline: 'A HOME MADE FOR MAKING MEMORIES',
    },
    modern: {
      opener: `Positioned at ${address}, this property delivers a compelling blend of livability and long-term value.`,
      adjective: 'smart',
      closer: 'With strong fundamentals and standout features, this is one to move on quickly. Request the full financial packet today.',
      emoji: '📈',
      hashtags: ['#RealEstateInvesting', '#JustListed', '#PropertyInvestment', '#SmartMoney', '#NewListing'],
      emailSubject: `New Listing Alert: High-Upside Opportunity at ${address}`,
      flyerHeadline: 'A SMART ADDITION TO YOUR PORTFOLIO',
    },
  } as const;

  const t = toneCopy[data.tone];

  const mlsDescription = `${t.opener} This ${data.propertyType.toLowerCase()} features ${beds} bedrooms and ${baths} bathrooms across ${sqft} square feet of thoughtfully designed living space. Highlights include ${highlightsText}. The ${t.adjective} finishes and attention to detail are evident throughout, offering modern conveniences alongside timeless appeal. Located in a desirable neighborhood with convenient access to local amenities, this home is ready to welcome its next owner. Offered at ${price}. ${t.closer}`;

  const socialPost = `${t.emoji} JUST LISTED ${t.emoji}\n${address}\n\n${beds} Beds | ${baths} Baths | ${sqft} sqft\nOffered at ${price}\n\nThis ${data.propertyType.toLowerCase()} stands out with ${firstHighlight}${
    highlights.length > 1 ? `, ${highlights.slice(1).join(', ')}` : ''
  } and so much more. ${t.closer}\n\nDM or comment "INFO" for details and to schedule your private tour!\n\n${t.hashtags.join(' ')}`;

  const emailBody = `Hi there,

I wanted to personally reach out about a new listing that just hit the market at ${address}.

${t.opener}

Quick highlights:
- ${beds} Bedrooms / ${baths} Bathrooms
- ${sqft} sq ft
- Key features: ${highlightsText}
- Asking: ${price}

${t.closer}

If you'd like more information or to schedule a private showing, reply to this email or call/text us. We look forward to helping you explore this opportunity.

Best regards,
Your Real Estate Team
`;

  const flyerCopy = `${t.flyerHeadline}

${address}

${beds} BEDS  |  ${baths} BATHS  |  ${sqft} SQFT
${price}

${capitalize(highlightsText)}.

${t.closer}

OPEN HOUSE THIS WEEKEND
Contact: (555) 123-4567 • info@yourealtor.com
`;

  return { mlsDescription, socialPost, emailSubject: t.emailSubject, emailBody, flyerCopy };
}

function mockGenerateAssets(data: PropertyFormData): Promise<GeneratedAssets> {
  return new Promise((resolve) => {
    setTimeout(() => resolve(generateMockAssets(data)), 1200);
  });
}

// ---------------------------------------------------------------------------
// Small shared UI pieces
// ---------------------------------------------------------------------------

function FormField({
  label,
  icon: Icon,
  children,
}: {
  label: string;
  icon: LucideIcon;
  children: React.ReactNode;
}) {
  return (
    <label className="block">
      <span className="mb-1 flex items-center gap-1.5 text-xs font-medium text-neutral-500">
        <Icon className="h-3.5 w-3.5" />
        {label}
      </span>
      {children}
    </label>
  );
}

function CopyButton({ isCopied, onClick }: { isCopied: boolean; onClick: () => void }) {
  return (
    <button
      type="button"
      onClick={onClick}
      className="inline-flex items-center gap-1.5 rounded-lg border border-neutral-200 px-3 py-1.5 text-sm font-medium text-neutral-600 transition-colors hover:bg-neutral-50"
    >
      {isCopied ? <Check className="h-4 w-4 text-green-600" /> : <Copy className="h-4 w-4" />}
      {isCopied ? 'Copied!' : 'Copy to Clipboard'}
    </button>
  );
}

// ---------------------------------------------------------------------------
// Property input form (left column)
// ---------------------------------------------------------------------------

interface PropertyFormProps {
  formData: PropertyFormData;
  highlightInput: string;
  isDragging: boolean;
  isGenerating: boolean;
  fileInputRef: React.RefObject<HTMLInputElement | null>;
  onFieldChange: <K extends keyof PropertyFormData>(field: K, value: PropertyFormData[K]) => void;
  onHighlightInputChange: (value: string) => void;
  onHighlightKeyDown: (e: React.KeyboardEvent<HTMLInputElement>) => void;
  onAddHighlight: () => void;
  onRemoveHighlight: (highlight: string) => void;
  onDragOver: (e: React.DragEvent<HTMLDivElement>) => void;
  onDragLeave: () => void;
  onDrop: (e: React.DragEvent<HTMLDivElement>) => void;
  onFilesSelected: (files: FileList | null) => void;
  onRemoveImage: (index: number) => void;
  onSubmit: (e: React.FormEvent) => void;
}

function PropertyForm({
  formData,
  highlightInput,
  isDragging,
  isGenerating,
  fileInputRef,
  onFieldChange,
  onHighlightInputChange,
  onHighlightKeyDown,
  onAddHighlight,
  onRemoveHighlight,
  onDragOver,
  onDragLeave,
  onDrop,
  onFilesSelected,
  onRemoveImage,
  onSubmit,
}: PropertyFormProps) {
  return (
    <form
      onSubmit={onSubmit}
      className="space-y-6 rounded-2xl border border-neutral-200 bg-white p-6 shadow-sm"
    >
      {/* Address */}
      <div>
        <label htmlFor="address" className="mb-1.5 flex items-center gap-1.5 text-sm font-medium text-neutral-700">
          <Home className="h-4 w-4 text-neutral-400" />
          Address / Location
        </label>
        <input
          id="address"
          type="text"
          required
          value={formData.address}
          onChange={(e) => onFieldChange('address', e.target.value)}
          placeholder="123 Maple Street, Springfield, IL"
          className={inputClass}
        />
      </div>

      {/* Specs grid */}
      <div className="grid grid-cols-2 gap-4 sm:grid-cols-3">
        <FormField label="Beds" icon={Bed}>
          <input
            type="number"
            min={0}
            value={formData.beds}
            onChange={(e) => onFieldChange('beds', e.target.value)}
            placeholder="4"
            className={inputClass}
          />
        </FormField>
        <FormField label="Baths" icon={Bath}>
          <input
            type="number"
            min={0}
            step="0.5"
            value={formData.baths}
            onChange={(e) => onFieldChange('baths', e.target.value)}
            placeholder="3"
            className={inputClass}
          />
        </FormField>
        <FormField label="Sq Ft" icon={Ruler}>
          <input
            type="number"
            min={0}
            value={formData.sqft}
            onChange={(e) => onFieldChange('sqft', e.target.value)}
            placeholder="2400"
            className={inputClass}
          />
        </FormField>
        <FormField label="Property Type" icon={Home}>
          <select
            value={formData.propertyType}
            onChange={(e) => onFieldChange('propertyType', e.target.value as PropertyType)}
            className={inputClass}
          >
            {PROPERTY_TYPES.map((type) => (
              <option key={type} value={type}>
                {type}
              </option>
            ))}
          </select>
        </FormField>
        <FormField label="Asking Price" icon={DollarSign}>
          <input
            type="text"
            inputMode="numeric"
            value={formData.price}
            onChange={(e) => onFieldChange('price', e.target.value)}
            placeholder="749,000"
            className={inputClass}
          />
        </FormField>
      </div>

      {/* Highlights tag input */}
      <div>
        <span className="mb-1.5 block text-sm font-medium text-neutral-700">Key Selling Highlights</span>
        <div className="rounded-lg border border-neutral-300 p-2 focus-within:border-indigo-500 focus-within:ring-1 focus-within:ring-indigo-500">
          <div className="flex flex-wrap items-center gap-1.5">
            {formData.highlights.map((highlight) => (
              <span
                key={highlight}
                className="inline-flex items-center gap-1 rounded-full bg-indigo-50 px-2.5 py-1 text-xs font-medium text-indigo-700"
              >
                {highlight}
                <button
                  type="button"
                  onClick={() => onRemoveHighlight(highlight)}
                  className="text-indigo-400 hover:text-indigo-700"
                >
                  <X className="h-3 w-3" />
                </button>
              </span>
            ))}
            <input
              type="text"
              value={highlightInput}
              onChange={(e) => onHighlightInputChange(e.target.value)}
              onKeyDown={onHighlightKeyDown}
              onBlur={onAddHighlight}
              placeholder={
                formData.highlights.length === 0
                  ? 'e.g. heated pool, quartz counters — press Enter to add'
                  : 'Add another...'
              }
              className="min-w-[160px] flex-1 border-0 bg-transparent p-1 text-sm text-neutral-900 placeholder:text-neutral-400 focus:outline-none focus:ring-0"
            />
          </div>
        </div>
      </div>

      {/* Tone selector */}
      <div>
        <span className="mb-1.5 block text-sm font-medium text-neutral-700">Target Tone</span>
        <div className="space-y-2">
          {TONE_OPTIONS.map((option) => (
            <label
              key={option.value}
              className={`flex cursor-pointer items-start gap-3 rounded-xl border p-3 transition-colors ${
                formData.tone === option.value
                  ? 'border-indigo-600 bg-indigo-50/60 ring-1 ring-indigo-600'
                  : 'border-neutral-200 hover:border-neutral-300'
              }`}
            >
              <input
                type="radio"
                name="tone"
                value={option.value}
                checked={formData.tone === option.value}
                onChange={() => onFieldChange('tone', option.value)}
                className="mt-1 h-4 w-4 border-neutral-300 text-indigo-600 focus:ring-indigo-600"
              />
              <span>
                <span className="block text-sm font-medium text-neutral-900">{option.label}</span>
                <span className="block text-xs text-neutral-500">{option.description}</span>
              </span>
            </label>
          ))}
        </div>
      </div>

      {/* Image upload */}
      <div>
        <span className="mb-1.5 block text-sm font-medium text-neutral-700">Property Photos</span>
        <div
          onDragOver={onDragOver}
          onDragLeave={onDragLeave}
          onDrop={onDrop}
          onClick={() => fileInputRef.current?.click()}
          className={`flex cursor-pointer flex-col items-center justify-center rounded-xl border-2 border-dashed p-6 text-center transition-colors ${
            isDragging ? 'border-indigo-500 bg-indigo-50/50' : 'border-neutral-300 bg-neutral-50 hover:border-neutral-400'
          }`}
        >
          <UploadCloud className={`h-8 w-8 ${isDragging ? 'text-indigo-500' : 'text-neutral-400'}`} />
          <p className="mt-2 text-sm font-medium text-neutral-700">Drag & drop photos here</p>
          <p className="text-xs text-neutral-400">or click to browse (JPG, PNG up to 10MB)</p>
          <input
            ref={fileInputRef}
            type="file"
            accept="image/*"
            multiple
            className="hidden"
            onChange={(e) => onFilesSelected(e.target.files)}
          />
        </div>

        {formData.images.length > 0 && (
          <ul className="mt-3 space-y-1.5">
            {formData.images.map((file, index) => (
              <li
                key={`${file.name}-${index}`}
                className="flex items-center justify-between rounded-lg border border-neutral-200 bg-neutral-50 px-3 py-1.5 text-sm"
              >
                <span className="truncate text-neutral-600">{file.name}</span>
                <button
                  type="button"
                  onClick={() => onRemoveImage(index)}
                  className="text-neutral-400 hover:text-neutral-700"
                >
                  <X className="h-4 w-4" />
                </button>
              </li>
            ))}
          </ul>
        )}
      </div>

      {/* Submit */}
      <button
        type="submit"
        disabled={isGenerating || !formData.address.trim()}
        className="flex w-full items-center justify-center gap-2 rounded-lg bg-neutral-900 px-4 py-2.5 text-sm font-semibold text-white transition-colors hover:bg-neutral-800 disabled:cursor-not-allowed disabled:opacity-50"
      >
        {isGenerating ? (
          <>
            <Loader2 className="h-4 w-4 animate-spin" />
            Generating Assets...
          </>
        ) : (
          <>
            <Sparkles className="h-4 w-4" />
            Generate Assets
          </>
        )}
      </button>
    </form>
  );
}

// ---------------------------------------------------------------------------
// Asset output (right column)
// ---------------------------------------------------------------------------

function EmptyState() {
  return (
    <div className="flex h-full min-h-[480px] flex-col items-center justify-center rounded-2xl border border-dashed border-neutral-300 bg-white p-10 text-center">
      <div className="mb-4 rounded-full bg-neutral-100 p-4">
        <Sparkles className="h-6 w-6 text-neutral-400" />
      </div>
      <h3 className="text-lg font-medium text-neutral-900">Your marketing package will appear here</h3>
      <p className="mt-2 max-w-sm text-sm text-neutral-500">
        Fill out the property details on the left and click “Generate Assets” to create an MLS
        description, social post, email pitch, and flyer copy.
      </p>
    </div>
  );
}

function LoadingState() {
  return (
    <div className="flex h-full min-h-[480px] flex-col items-center justify-center rounded-2xl border border-neutral-200 bg-white p-10 text-center">
      <Loader2 className="h-8 w-8 animate-spin text-neutral-400" />
      <h3 className="mt-4 text-lg font-medium text-neutral-900">Generating your marketing package...</h3>
      <p className="mt-2 max-w-sm text-sm text-neutral-500">
        Crafting a listing description, social post, email pitch, and flyer copy tailored to your inputs.
      </p>
    </div>
  );
}

interface AssetOutputProps {
  assets: GeneratedAssets | null;
  isGenerating: boolean;
  activeTab: AssetTabKey;
  copiedTab: AssetTabKey | null;
  onTabChange: (tab: AssetTabKey) => void;
  onCopy: (tab: AssetTabKey, text: string) => void;
}

function AssetOutput({ assets, isGenerating, activeTab, copiedTab, onTabChange, onCopy }: AssetOutputProps) {
  if (isGenerating) return <LoadingState />;
  if (!assets) return <EmptyState />;

  const getTabText = (tab: AssetTabKey): string => {
    switch (tab) {
      case 'mls':
        return assets.mlsDescription;
      case 'social':
        return assets.socialPost;
      case 'email':
        return `Subject: ${assets.emailSubject}\n\n${assets.emailBody}`;
      case 'flyer':
        return assets.flyerCopy;
    }
  };

  return (
    <div className="flex h-full flex-col rounded-2xl border border-neutral-200 bg-white shadow-sm">
      <div className="flex flex-wrap gap-1 border-b border-neutral-200 p-2">
        {TAB_CONFIG.map(({ key, label, icon: Icon }) => (
          <button
            key={key}
            type="button"
            onClick={() => onTabChange(key)}
            className={`inline-flex items-center gap-1.5 rounded-lg px-3 py-1.5 text-sm font-medium transition-colors ${
              activeTab === key
                ? 'bg-neutral-900 text-white'
                : 'text-neutral-500 hover:bg-neutral-100 hover:text-neutral-900'
            }`}
          >
            <Icon className="h-4 w-4" />
            {label}
          </button>
        ))}
      </div>

      <div className="flex-1 p-6">
        {activeTab === 'email' ? (
          <div>
            <div className="mb-4 rounded-lg border border-neutral-200 bg-neutral-50 p-3">
              <span className="text-xs font-medium uppercase tracking-wide text-neutral-400">Subject Line</span>
              <p className="mt-0.5 font-medium text-neutral-900">{assets.emailSubject}</p>
            </div>
            <pre className="whitespace-pre-wrap font-sans text-sm leading-relaxed text-neutral-700">
              {assets.emailBody}
            </pre>
          </div>
        ) : (
          <pre className="whitespace-pre-wrap font-sans text-sm leading-relaxed text-neutral-700">
            {getTabText(activeTab)}
          </pre>
        )}

        <div className="mt-6 flex justify-end border-t border-neutral-100 pt-4">
          <CopyButton isCopied={copiedTab === activeTab} onClick={() => onCopy(activeTab, getTabText(activeTab))} />
        </div>
      </div>
    </div>
  );
}

// ---------------------------------------------------------------------------
// Page
// ---------------------------------------------------------------------------

export default function ListingGeneratorDashboard() {
  const [formData, setFormData] = useState<PropertyFormData>(INITIAL_FORM_DATA);
  const [highlightInput, setHighlightInput] = useState('');
  const [isDragging, setIsDragging] = useState(false);
  const [isGenerating, setIsGenerating] = useState(false);
  const [assets, setAssets] = useState<GeneratedAssets | null>(null);
  const [activeTab, setActiveTab] = useState<AssetTabKey>('mls');
  const [copiedTab, setCopiedTab] = useState<AssetTabKey | null>(null);
  const fileInputRef = useRef<HTMLInputElement>(null);

  const updateField = <K extends keyof PropertyFormData>(field: K, value: PropertyFormData[K]) => {
    setFormData((prev) => ({ ...prev, [field]: value }));
  };

  const addHighlight = () => {
    const trimmed = highlightInput.trim().replace(/,$/, '');
    if (trimmed && !formData.highlights.includes(trimmed)) {
      updateField('highlights', [...formData.highlights, trimmed]);
    }
    setHighlightInput('');
  };

  const removeHighlight = (highlight: string) => {
    updateField(
      'highlights',
      formData.highlights.filter((h) => h !== highlight),
    );
  };

  const handleHighlightKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Enter' || e.key === ',') {
      e.preventDefault();
      addHighlight();
    } else if (e.key === 'Backspace' && highlightInput === '' && formData.highlights.length > 0) {
      updateField('highlights', formData.highlights.slice(0, -1));
    }
  };

  const handleFiles = useCallback((fileList: FileList | null) => {
    if (!fileList) return;
    const newFiles = Array.from(fileList).filter((f) => f.type.startsWith('image/'));
    setFormData((prev) => ({ ...prev, images: [...prev.images, ...newFiles] }));
  }, []);

  const handleDrop = (e: React.DragEvent<HTMLDivElement>) => {
    e.preventDefault();
    setIsDragging(false);
    handleFiles(e.dataTransfer.files);
  };

  const removeImage = (index: number) => {
    setFormData((prev) => ({ ...prev, images: prev.images.filter((_, i) => i !== index) }));
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!formData.address.trim()) return;
    setIsGenerating(true);
    try {
      const result = await mockGenerateAssets(formData);
      setAssets(result);
      setActiveTab('mls');
    } finally {
      setIsGenerating(false);
    }
  };

  const handleCopy = async (tab: AssetTabKey, text: string) => {
    try {
      await navigator.clipboard.writeText(text);
      setCopiedTab(tab);
      setTimeout(() => setCopiedTab((current) => (current === tab ? null : current)), 2000);
    } catch {
      // Clipboard write failed (e.g. permissions) — fail silently for the mock UI.
    }
  };

  return (
    <div className="min-h-screen bg-neutral-50 text-neutral-900">
      <div className="mx-auto max-w-7xl px-4 py-10 sm:px-6 lg:px-8">
        <header className="mb-8">
          <div className="flex items-center gap-2 text-neutral-500">
            <Sparkles className="h-5 w-5" />
            <span className="text-sm font-medium uppercase tracking-wide">AI Marketing Studio</span>
          </div>
          <h1 className="mt-2 text-3xl font-semibold tracking-tight text-neutral-900 sm:text-4xl">
            Real Estate Listing & Marketing Asset Generator
          </h1>
          <p className="mt-2 max-w-2xl text-neutral-500">
            Fill in the property details once, generate a full marketing package — MLS description, social post,
            email pitch, and flyer copy — in seconds.
          </p>
        </header>

        <div className="grid grid-cols-1 gap-8 lg:grid-cols-12">
          <div className="lg:col-span-5">
            <PropertyForm
              formData={formData}
              highlightInput={highlightInput}
              isDragging={isDragging}
              isGenerating={isGenerating}
              fileInputRef={fileInputRef}
              onFieldChange={updateField}
              onHighlightInputChange={setHighlightInput}
              onHighlightKeyDown={handleHighlightKeyDown}
              onAddHighlight={addHighlight}
              onRemoveHighlight={removeHighlight}
              onDragOver={(e) => {
                e.preventDefault();
                setIsDragging(true);
              }}
              onDragLeave={() => setIsDragging(false)}
              onDrop={handleDrop}
              onFilesSelected={handleFiles}
              onRemoveImage={removeImage}
              onSubmit={handleSubmit}
            />
          </div>

          <div className="lg:col-span-7">
            <AssetOutput
              assets={assets}
              isGenerating={isGenerating}
              activeTab={activeTab}
              copiedTab={copiedTab}
              onTabChange={setActiveTab}
              onCopy={handleCopy}
            />
          </div>
        </div>
      </div>
    </div>
  );
}
